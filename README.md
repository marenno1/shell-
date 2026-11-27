Install-Language pl-PL
Set-SystemPreferredUILanguage pl-PL
Set-WinSystemLocale pl-PL
Set-WinUILanguageOverride pl-PL
Set-WinDefaultInputMethodOverride "0415:00000415"
Set-WinHomeLocation 191
Set-Culture pl-PL
Set-WinUserLanguageList pl-PL -Force
Copy-UserInternationalSettingsToSystem -WelcomeScreen $true -NewUser $true
Uninstall-Language de-DE
Restart-Computer
