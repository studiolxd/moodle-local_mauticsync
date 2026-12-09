# Mautic sync (local_mauticsync)

Adds an optional marketing consent checkbox to Moodle's self-registration form and, when a new user ticks
it, subscribes their email address to a segment of a [Mautic](https://www.mautic.org/) instance, together
with a record of the consent.

## What it does

- **Sign-up form**: adds the checkbox *"I want to receive email marketing communications (I can unsubscribe
  anytime)."*, unticked by default.
- **On account creation**: if the box was ticked and the new account's email matches the one entered in the
  form (within five minutes), the plugin finds the contact in Mautic by email, creates it if it does not
  exist, and adds it to the configured segment.
- **Consent record**: new contacts are created with three custom fields: `gdpr_ip` (the user's IP address),
  `gdpr_source` (`moodle: signup`) and `gdpr_consent_at` (UTC date and time).
- **Never blocks registration**: if Mautic is unreachable or not configured, the account is created anyway
  and the error is reported through Moodle's developer debugging.

Accounts created any other way (administrators, uploads, web services, other authentication methods) are
never sent to Mautic.

## Requirements

- Moodle 4.5 to 5.3, PHP 8.1 or later.
- Self-registration enabled (*Site administration › Plugins › Authentication › Manage authentication ›
  Self registration*, usually *Email-based self-registration*).
- A Mautic instance with the API and HTTP Basic Auth enabled (*Mautic › Settings › Configuration › API
  Settings*), a user for the API, and the custom contact fields `gdpr_ip`, `gdpr_source` and
  `gdpr_consent_at` if you want the consent record stored.

## Installation

1. Copy the plugin to `local/mauticsync` in your Moodle code (`public/local/mauticsync` from Moodle 5.1),
   or install it from *Site administration › Plugins › Install plugins*.
2. Visit *Site administration › Notifications* to finish the installation.

## Configuration

*Site administration › Plugins › Local plugins › Mautic sync*:

| Setting | Description |
| --- | --- |
| Mautic base URL | For example `https://marketing.example.com`, without a trailing slash. |
| Username / Password | The Mautic API user (HTTP Basic Auth). |
| Marketing segment | The segment contacts are added to. The list is loaded from Mautic once the connection works. |

## Privacy

The plugin implements Moodle's Privacy API: it declares that the email address and the IP address of users
who give consent are sent to the external Mautic instance. It stores no personal data in Moodle. Data held
in Mautic must be managed there (export, unsubscribe, deletion).

## Development

Continuous integration with [moodle-plugin-ci](https://github.com/moodlehq/moodle-plugin-ci) on GitHub
Actions: code checks, PHPUnit and Grunt on Moodle 4.5, 5.1, 5.2 and 5.3, with PostgreSQL and MariaDB.

## License

2025 Studio LXD <hello@studiolxd.com>

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General
Public License as published by the Free Software Foundation, either version 3 of the License, or (at your
option) any later version. See [LICENSE](LICENSE).
