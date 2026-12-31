[![hacs_badge](https://img.shields.io/badge/HACS-Custom-41BDF5.svg?style=for-the-badge)](https://github.com/hacs/integration)
# SmartThings Home Assistant Integration
Custom component to allow control of SmartThings devices in [Home Assistant](https://home-assistant.io).

## Credit
- This is a lightly modified version of the existing Home Assistant core integration with adaptations for my specific setup.

## Install
1. Ensure Home Assistant is updated to version 2026.12.0 or newer.
2. Use HACS and add as a [custom repo](https://hacs.xyz/docs/faq/custom_repositories); or download and manually move to the `custom_components` folder.
3. Once the integration is installed follow the standard process to setup via UI and search for `SmartThings`.
4. When prompted, enter a SmartThings [personal access token](https://account.smartthings.com/tokens) with the `application` scopes selected. This requires an active [SmartThings API plan](https://developer.smartthings.com/console/service-integrations/manage-plans).
5. Follow the remaining prompts to sign in to SmartThings.

## Upgrade to 3.0.0
SmartThings must be reconnected after upgrading from an earlier version. Restart Home Assistant, then follow the reauthentication prompt and enter a personal access token as described above.
