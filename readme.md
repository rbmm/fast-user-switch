how "Fast" user switch implemented in ShellExperienceHost.exe ( current implementation )

Hermes JavaScript ( hermes::vm from hermes.dll) call 

```
BOOL winrt::impl::produce<winrt::WindowsUdk::System::UserProfile::implementation::AccountSwitcherUser,
winrt::WindowsUdk::System::UserProfile::IAccountSwitcherUser>::SwitchTo()
```

from windowsudk.shellcommon.dll which call

```
winrt::impl::consume_Windows_Internal_Shell_StartUI_IUserTileSwitchUser<
winrt::Windows::Internal::Shell::StartUI::IUserTileSwitchUser>::SwitchTo()
```

this function do RPC call to RuntimeBroker.exe - windows.internal.shell.broker.dll

`UserTileSwitchUser::SwitchTo()` method called from `Windows::Internal::Shell::StartUI::UserTileSwitchUser` namespace

```
namespace Windows {

	namespace Internal {

		namespace Shell {

			namespace StartUI {

				class UserTileSwitchUser
				{
					PWSTR m_szUserSid;

					virtual HRESULT STDAPICALLTYPE SwitchTo()
					{
						HRESULT hr = S_OK;
						HKEY hKey;
						if (NOERROR == RegOpenKeyExW(HKEY_LOCAL_MACHINE,
							L"SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Authentication\\LogonUI\\UserSwitch", 0,
							KEY_SET_VALUE, &hKey))
						{
							RegSetValueExW(hKey, L"UserSID", 0, REG_SZ, m_szUserSid, (1 + (ULONG)wcslen(m_szUserSid)) * sizeof(WCHAR));

							SHRegSetBOOL(hKey, L"Enabled", PCWSTR lpValue, TRUE);

							RegCloseKey(hKey);
						}

						if (IsLogoffRequiredForUserSwitching())
						{
							LogoffWindowsDialog();
							return S_OK;
						}

						BOOL bEnabled;
						static const char c_retailDemoValueEnabled[] = "Enabled";
						RegGetValueW(HKEY_LOCAL_MACHINE, 
							L"OSDATA\\Software\\Microsoft\\Windows\\CurrentVersion\\RetailDemo\\OobeWrite", 
							c_retailDemoValueEnabled, RRF_SUBKEY_WOW6464KEY|RRF_RT_REG_DWORD, 0, 
							&bEnabled, sizeof(bEnabled));

						// ...

						DisconnectWindowDialog (0);
					}
				};

			}
		}
	};

};
```

so first SwitchTo() try set selected "UserSID" in 
`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\LogonUI\UserSwitch`

note that 'NT AUTHORITY\Authenticated Users' [WellKnownGroup] ( S-1-5-11 ) have KEY_SET_VALUE to this key

then `DisconnectWindowDialog(0)` is called which by fact call `CloseWindowsDialog(hwndUnused, Shutdown_Disconnect, 0);`

some api/interface declarations

```
enum LOCKACTION { Shutdown_Logoff = 1, Shutdown_Shutdown, Shutdown_Disconnect };

class DECLSPEC_UUID("f9bcb2f0-7df0-4a39-932e-bdef29dfb16b") AuthUISessionControl;

MIDL_INTERFACE("3d941c1a-a204-4435-a8a1-d91ed05896a5") IAuthUISessionControl : public IUnknown
{
	virtual HRESULT STDAPICALLTYPE Disconnect(_In_ BOOL bWait) = 0;
	virtual HRESULT STDAPICALLTYPE GetLockAction(_Out_ LOCKACTION *) = 0;
};

EXTERN_C_START

// CloseWindowsDialog(hwndUnused, Shutdown_Logoff, 0);
// #54
WINBASEAPI BOOL WINAPI LogoffWindowsDialog(HWND hwndUnused);
// CloseWindowsDialog(hwndUnused, Shutdown_Disconnect, 0);
// #254
// https://undoc.airesoft.co.uk/shell32.dll/DisconnectWindowsDialog.php
WINBASEAPI void WINAPI DisconnectWindowDialog (HWND hwndUnused);

// https://undoc.airesoft.co.uk/user32.dll/IsSETEnabled.php
WINBASEAPI BOOL WINAPI IsSETEnabled();

EXTERN_C_END

HWND GetShutdownHookWindow()
{
	if (HWND hwnd = GetForegroundWindow())
	{
		if (IsWindowVisible(hwnd))
		{
			if (GetWindowLongW(hwnd, GWL_EXSTYLE) & WS_EX_TOPMOST)
			{
				if (HMONITOR hMonitor = MonitorFromWindow(hwnd, MONITOR_DEFAULTTONEAREST))
				{
					MONITORINFO mi = { sizeof(mi) };
					RECT rc;
					if (GetMonitorInfoW(hMonitor, &mi) && 
						GetWindowRect(hwnd) && 
						IntersectRect(&mi.rcWork, &rc, &mi.rcMonitor) &&
						EqualRect(&mi.rcWork, &mi.rcMonitor))
					{
						return hwnd;
					}
				}

			}
		}
	}

	return 0;
}

BOOL CallShutdownHook(_In_ LOCKACTION action, _Out_opt_ PDWORD_PTR lpdwResult)
{
	if (HWND hwnd = GetShutdownHookWindow())
	{
		PCWSTR lpString;

		switch (action)
		{
		case Shutdown_Logoff:
			lpString = L"ShellShutdown_Logoff";
			break;
		case Shutdown_Shutdown:
			lpString = L"ShellShutdown_Shutdown";
			break;
		case Shutdown_Disconnect:
			lpString = L"ShellShutdown_Disconnect";
			break;
		default:
			return FALSE;
		}

		if (UINT umsg = RegisterWindowMessageW(lpString))
		{
			if (SendMessageTimeoutW(hwnd, umsg, 0, 0, SMTO_ABORTIFHUNG, 1000, lpdwResult) && 
				*lpdwResult == ~0)
			{
				*lpdwResult = 0;
				return TRUE;
			}
		}
	}

	return FALSE;
}

ULONG WINAPI ShutdownThreadProc(void *);

ULONG CloseWindowsDialog(HWND hwndUnused, LOCKACTION action, ULONG edi)
{
	DWORD_PTR dwResult = 0;
	if (CallShutdownHook(action, &dwResult))
	{
		if (dwResult)
		{
			//CloseHandle(CreateThread(0, 0, ShutdownThreadProc, ));
		}
		return NOERROR;
	}

	switch (action)
	{
	case Shutdown_Logoff:
		dwResult = 1;
		//CloseHandle(CreateThread(0, 0, ShutdownThreadProc, ));
		break;
	case Shutdown_Shutdown:
		if (IsSETEnabled())
		{
			//...
		}
		//...
		break;
	case Shutdown_Disconnect:
		BOOLEAN bWait = FALSE;
		IAuthUISessionControl* pSessionControl;
		if (0 <= CoCreateInstance(__uuidof(AuthUISessionControl), 0, CLSCTX_INPROC_SERVER, IID_PPV_ARGS(&pSessionControl)))
		{
			// WinStationDisconnect(WTS_CURRENT_SERVER_HANDLE, WTS_CURRENT_SESSION, FALSE);
			pSessionControl->Disconnect(FALSE);
			pSessionControl->Release();
		}
		break;
	default:
		return FALSE;
	}
}

bool IsLogoffRequiredForUserSwitching();

HRESULT SHRegSetBOOL(HKEY hKey, PCWSTR lpValueName, PCWSTR , BOOL b);
```

so by fact finally called `WinStationDisconnect(WTS_CURRENT_SERVER_HANDLE, WTS_CURRENT_SESSION, FALSE);`
or `WTSDisconnectSession` if want

