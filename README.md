# LockShade

**[Repository](https://github.com/W-i-n-7/LockShade)**

> **AI-generated project:** This entire project, including its code and documentation, was generated with AI.

A Vector/Xposed module that attempts to block the notification shade and Quick Settings while the lock screen is showing.

## Installation

1. Download and install the APK from this repository's releases.
2. In Vector, enable **LockShade** and select **System UI** (`com.android.systemui`) as its only scope.
3. Reboot the phone.
4. Test the pull-down panel while locked and unlocked. Also check PIN entry, biometrics, calls and emergency access.

## Troubleshooting

If the panel still opens, confirm the module is enabled, scoped to System UI and that the phone has rebooted. Look for `LockShade:` entries in Vector's logs after testing; they report hook installation and the first calls detected while locked. Include those entries and your firmware build number when reporting an issue. Review logs for sensitive information before sharing them.

To remove the module, disable it in Vector, reboot, then uninstall it.
