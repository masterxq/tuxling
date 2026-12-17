# Notifications that stay

## Problem

On a phone, notifications are how you learn what you missed: a call, a message, an alarm. In Plasma they cannot be
relied on for that:

- **The end of the popup closes the notification.** It stays in the list as history, but its application is told
  that it expired and its actions are gone. Example: a message arrives while the phone is in your pocket; when you
  open the list later, tapping the card no longer opens the chat.
- **The application exits, the card is dead.** Nobody is left to handle a tap.
- **The shell restarts, everything is gone.** The notification service is part of the shell. After a crash or a
  restart of the shell the list is empty, and the applications have lost their notifications, too. Example: a
  missed call from an hour ago is no longer shown anywhere.

## Concept

A notification stays, with its actions, until the user dismisses it or its application withdraws it, whatever
happens to the popup, the application or the shell in between. Two things make that work.

**1. The lifetime of a notification no longer follows its popup.**

![Lifetime of a notification](notifications-lifetime.svg)

- The end of the popup closes the popup, not the notification: the application is not told that it expired, and
  its actions keep working from the list, the lock screen and the status bar. Notifications marked `transient` and
  those whose application set a timeout itself are closed with the popup, as before.
- When an application updates a notification after its popup ended, it alerts like a new one. An update that is
  not worth an alert carries the hint `x-kde-silent-update`. Example: a second message in the same chat alerts
  again; the chat being read on another device only lowers the counter.
- When the application no longer runs, the card stays and a tap starts the application. This needs a default
  action and the desktop entry of an application the user can see; the other actions are dropped. Example: the
  messenger was closed to save battery, its card for an unread message still opens it.

**2. The notification service leaves the shell.**

![Who talks to whom](notifications-structure.svg)

`plasma-notificationd`, a small process without a user interface, owns `org.freedesktop.Notifications` and keeps
what is open. The shell registers with it, as the lock screen already does, receives what is open and decides
everything as before: the rules are the same code with and without the daemon, the daemon only keeps and forwards.

- Applications notice nothing and need no new API. The owner of the bus name no longer changes when the shell
  restarts, so they keep their notifications and still get the actions afterwards.
- The shell tells the daemon which notifications are past their popup and which are read. A shell that starts
  later gets them back in that state, so they do not alert a second time. Example: the shell crashes while three
  messages and a missed call are in the list; a few seconds later all four are back, silently, and tapping the
  missed call opens the call history.
- The daemon is started over D-Bus when the shell first needs it and restarted by systemd if it crashes. Without
  it, or when it cannot be started, the shell provides the service itself as it always did.

## Using it

Both parts are off by default and are switched on in `plasmanotifyrc`, section `[Notifications]`. They do not
depend on a device or on Plasma Mobile.

| Key | Effect |
|---|---|
| `KeepExpired=true` | a notification stays open after its popup; a tap starts an application that exited |
| `UseDaemon=true` | `plasma-notificationd` owns the service and keeps what is open over a restart of the shell |

What an application can do to work well with it:

- Give a default action and the `desktop-entry` hint, otherwise a tap cannot start it once it exited.
- Withdraw a notification when its reason is gone (the message was read, the call was seen), not when the
  application exits.
- Mark only short-lived hints as `transient`, and updates that should not alert with `x-kde-silent-update`.
- Do not send a notification again when the shell comes back: it is still there.

## Limits

- What is open is kept in memory. It does not outlive a reboot, a logout or a crash of the daemon itself.
- Progress displays (copying, downloads) use another interface, stay in the shell and are lost with it.
- Notifications of sandboxed applications (desktop portal) are still kept by the shell.

## State

In daily use on our phones with Plasma 6.7; not submitted upstream yet. Two tests run in every package build of
plasma-workspace (`lifetime_test` for the rules, `daemon_test` for a shell with the daemon), and a script checks
the same on a phone, including a shell that is killed.

## Patches

- [plasma-workspace: keep notifications open after their popup, start the application of a sender that is gone](https://github.com/masterxq/pocket-debs/blob/main/plasma-workspace/patches/0021-notificationmanager-keep-notifications-open-start-the-application-of-a-gone-sender.patch)
- [plasma-workspace: plasma-notificationd and the shell's side of it](https://github.com/masterxq/pocket-debs/blob/main/plasma-workspace/patches/0022-notificationmanager-plasma-notificationd-keeps-the-notifications-over-a-restart-of-the-shell.patch)
- [Plasma Mobile: switch both on, lock screen with the filters of the list, do not disturb survives a restart](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0051-notifications-lock-screen-filters-do-not-disturb-state-keep-open.patch)
- [Plasma Mobile: no second alert after a restart of the shell](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0052-notifications-use-plasma-notificationd.patch)
- [Plasma Dialer: a notification for every missed call, withdrawn once the call history has shown it](https://github.com/masterxq/pocket-debs/blob/main/plasma-dialer/patches/0027-daemon-notification-for-every-missed-call.patch)
