# Fixed bugs

120 bugs fixed in the software tuxling builds on, ordered by component. A bug here means that a program did not do what it is meant to do: it crashed, hung, showed something wrong, lost input, kept a wrong state, woke the phone needlessly or a function did not work. Only our own fixes count, carried as patches in [pocket-debs](https://github.com/masterxq/pocket-debs); new features, translations, speed-ups, fixes of our own earlier patches and backports of upstream fixes are not counted.

## Plasma Mobile
- A SIM swapped in later reused the mobile data connection detected for the previous SIM ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0002-autodetectapn-bind-to-sim-no-autoconnect-several-modems.patch))
- After a wrong PIN the lock screen retried thousands of times during the fail delay and rejected a PIN typed meanwhile without checking it ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0009-lockscreen-wait-for-the-fail-delay.patch))
- A second finger on the lock screen keypad (fast typing with two thumbs) turned a key tap into a swipe that closed the keypad and cleared the PIN ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0011-swipearea-follow-only-the-starting-finger.patch))
- With the keypad open, notifications hidden behind it still took touches and cancelled key taps ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0012-lockscreen-no-input-to-hidden-content.patch))
- A notification stayed open after one of its actions was invoked ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0014-notifications-valid-invoke-behavior-close-after-action.patch))
- Notifications about moved or deleted files only expired instead of closing after their action ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0014-notifications-valid-invoke-behavior-close-after-action.patch))
- Inline replies typed into a notification were never sent ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0015-notifications-send-inline-replies-keep-popup-actions.patch))
- Popups of notifications with a reply action hid all other actions ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0015-notifications-send-inline-replies-keep-popup-actions.patch))
- A notification action tapped on the lock screen ran on a much later, unrelated unlock ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0016-lockscreen-pending-action-only-if-unlock-follows.patch))
- Without authentication, opening the keypad unlocked without running the pending notification action ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0016-lockscreen-pending-action-only-if-unlock-follows.patch))
- Inline replies in the action drawer could not be typed, the drawer never got keyboard focus ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0018-actiondrawer-keyboard-input-for-inline-replies.patch))
- The PIN labels of the lock screen stayed untranslated: the code looked them up in the wrong translation domain ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0019-lockscreen-translate-the-pin-labels.patch))
- The age of notifications on the lock screen ("5m ago") stayed untranslated: the code looked it up in the wrong translation domain ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0024-notifications-privacy-levels-lock-screen-popups-drawer.patch))
- Notification cards on the lock screen were empty with the software renderer ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0025-notifications-summarized-status-bar-icons-long-press.patch))
- Strings of the action drawer such as "Clear All Notifications" stayed untranslated: the code looked them up in the wrong translation domain ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0026-mobileshell-translate-in-the-domain-of-the-module.patch))
- An incoming call or notification that started the feedback daemon neither vibrated nor lit the LED ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0027-hapticsplugin-feedback-events-starting-the-daemon-not-twice.patch))
- A key tap on the lock screen keypad that slid slightly became a swipe, losing the digit or closing the keypad ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0028-lockscreen-keys-keep-their-touch-while-the-finger-stays.patch))
- The brightness slider stayed hidden until plasmashell restarted when PowerDevil started after the shell ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0030-screenbrightness-follow-powerdevil-starting-after-the-shell.patch))
- The brightness slider showed the minimum after login although the screen was bright ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0035-brightness-slider-screenbrightness-service-and-auto-brightness-button.patch))
- The homescreen search field kept the focus and the on-screen keyboard after the search closed ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-mobile/patches/0034-folio-search-focus-only-while-open.patch))

## Mesa (Panfrost, PanVK)
- A buffer whose KMS handle was exported could be recycled while another process still used it ([patch](https://github.com/masterxq/pocket-debs/blob/main/mesa/patches/0001-panfrost-mark-bo-shared-on-kms-handle-export.patch))
- MediaTek tiled (MM21) video frames imported through EGL were only partly detiled before Valhall, the rest stayed black or green ([patch](https://github.com/masterxq/pocket-debs/blob/main/mesa/patches/0002-panfrost-fix-mtk-detiling-before-valhall.patch))
- Two Vulkan devices in one process shared one GPU address space, so their memory was not kept apart (before v10) ([patch](https://github.com/masterxq/pocket-debs/blob/main/mesa/patches/0005-panvk-open-a-separate-drm-file-for-each-vkdevice-before-v10.patch))
- Robust accesses to cube storage images were bounds-checked on truncated coordinates before v9 ([patch](https://github.com/masterxq/pocket-debs/blob/main/mesa/patches/0006-panvk-check-cube-storage-image-bounds-before-v9.patch))
- textureQueryLod returned a rounded level instead of the fractional LOD for trilinear samplers on Bifrost ([patch](https://github.com/masterxq/pocket-debs/blob/main/mesa/patches/0007-pan-bi-panvk-keep-the-fractional-texturequerylod-for-triline.patch))
- Texel offsets went the wrong way with MIRRORED_REPEAT on Bifrost, in three sampling paths (explicit LOD, explicit gradients, implicit LOD) (patches [1](https://github.com/masterxq/pocket-debs/blob/main/mesa/patches/0008-panvk-fix-mirrored-repeat-texel-offsets-for-explicit-lod-bef.patch), [2](https://github.com/masterxq/pocket-debs/blob/main/mesa/patches/0009-pan-bi-panvk-fix-mirrored-repeat-texel-offsets-for-explicit.patch), [3](https://github.com/masterxq/pocket-debs/blob/main/mesa/patches/0010-pan-bi-panvk-fix-mirrored-repeat-texel-offsets-with-implicit.patch))
- Axis-aligned lines on integer coordinates could vanish before v9 ([patch](https://github.com/masterxq/pocket-debs/blob/main/mesa/patches/0011-panvk-offset-rectangular-lines-by-one-sub-pixel-before-v9.patch))
- Indexed indirect draws whose indices were all restart indices got a wrapped-around vertex range ([patch](https://github.com/masterxq/pocket-debs/blob/main/mesa/patches/0012-pan-libpan-turn-an-empty-index-range-into-a-null-draw.patch))
- Indirect and indexed draws without vertex buffers failed with VK_ERROR_OUT_OF_DEVICE_MEMORY ([patch](https://github.com/masterxq/pocket-debs/blob/main/mesa/patches/0013-panvk-jm-allow-indirect-and-indexed-draws-without-vertex-buf.patch))
- The fragment renderer state was not updated when the input attachment map changed ([patch](https://github.com/masterxq/pocket-debs/blob/main/mesa/patches/0014-panvk-jm-re-emit-the-fragment-rsd-when-the-input-attachment.patch))
- The polygon heap was only reset in the first batch of a command buffer, later batches kept growing it ([patch](https://github.com/masterxq/pocket-debs/blob/main/mesa/patches/0015-panvk-jm-reset-the-polygon-heap-in-every-batch.patch))
- A failed job submission was only caught by an assert instead of reporting VK_ERROR_DEVICE_LOST ([patch](https://github.com/masterxq/pocket-debs/blob/main/mesa/patches/0017-panvk-jm-report-a-failed-job-submission-as-device-loss.patch))

## Plasma Workspace (notifications, user settings)
- Enrolling or deleting a fingerprint failed when typing the password for authorization took longer than 25 s ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-workspace/patches/0002-kcm-users-no-dbus-timeout-during-fingerprint-authorization.patch))
- Fingerprint enrollment kept asking for the finger after fprintd had rejected it as a duplicate ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-workspace/patches/0003-kcm-users-fingerprint-duplicate-and-stopped-enrollment.patch))
- After a cancelled fingerprint enrollment the next one showed "Fingerprint enrollment has failed." ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-workspace/patches/0003-kcm-users-fingerprint-duplicate-and-stopped-enrollment.patch))
- The fingerprint dialog logged an error for every footer button ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-workspace/patches/0004-kcm-users-fingerprint-dialog-no-flat-footer-buttons.patch))
- Inline replies from a notification watcher (the lock screen) were silently dropped ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-workspace/patches/0005-notificationmanager-watcher-replies-calls-before-exit.patch))
- Notification actions invoked right before the lock screen exits could be lost ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-workspace/patches/0005-notificationmanager-watcher-replies-calls-before-exit.patch))
- Portal notifications with urgent priority never became critical ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-workspace/patches/0006-notificationmanager-visibility-per-view-lock-screen-hints.patch))
- The display hint of portal notifications was read under the wrong name ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-workspace/patches/0006-notificationmanager-visibility-per-view-lock-screen-hints.patch))
- Notification watchers only saw notifications that arrived after they registered, and never portal notifications ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-workspace/patches/0007-notificationmanager-watchers-get-existing-and-portal-notifications.patch))
- Rebuilding notification groups during a model reset announced removed rows, which crashed views ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-workspace/patches/0010-notificationmanager-group-by-conversation.patch))

## KWin
- A window stayed shrunk after the on-screen keyboard closed when it was resized twice before the client answered ([patch](https://github.com/masterxq/pocket-debs/blob/main/kwin/patches/0002-xdgshell-resize-back-while-a-configure-is-pending.patch))
- Fullscreen and maximized windows kept a wrong size after rotating the screen ([patch](https://github.com/masterxq/pocket-debs/blob/main/kwin/patches/0003-xdgshell-keep-requested-geometry-of-fullscreen-windows.patch))
- Applications in the background could open or close the on-screen keyboard over the active window ([patch](https://github.com/masterxq/pocket-debs/blob/main/kwin/patches/0008-textinput-panel-requests-only-from-the-focused-client.patch))
- The on-screen keyboard closed when moving from one text field to the next (text-input-v2) ([patch](https://github.com/masterxq/pocket-debs/blob/main/kwin/patches/0009-inputmethod-keep-active-when-text-input-v2-is-re-enabled.patch))
- A closed on-screen keyboard came back as soon as the application changed the text of the field ([patch](https://github.com/masterxq/pocket-debs/blob/main/kwin/patches/0010-inputmethod-forget-show-request-when-the-input-method-hides-the-panel.patch))
- The first tap into a text field after the keyboard started showed no keyboard ([patch](https://github.com/masterxq/pocket-debs/blob/main/kwin/patches/0011-inputmethod-show-a-panel-requested-before-activation.patch))
- The on-screen keyboard stayed hidden behind full-screen overlay surfaces such as shell drawers ([patch](https://github.com/masterxq/pocket-debs/blob/main/kwin/patches/0012-inputpanel-raise-the-panel-when-it-is-shown.patch))
- Closed windows that were not painted (for example while locked) were never released, which made clients hang after a few notifications on the lock screen ([patch](https://github.com/masterxq/pocket-debs/blob/main/kwin/patches/0013-sliding-effects-do-not-keep-closed-windows-that-are-not-painted.patch))

## KOnlineAccounts
- On a phone, adding or configuring an account opened the desktop System Settings instead of the phone's settings app ([patch](https://github.com/masterxq/pocket-debs/blob/main/konlineaccounts/patches/0002-Open-the-settings-through-the-systemsettings-URL-sch.patch))
- A request for a new account did nothing while the accounts module was already open ([patch](https://github.com/masterxq/pocket-debs/blob/main/konlineaccounts/patches/0003-kcm-open-the-requested-page-also-when-already-shown-.patch))
- The account creation dialog overflowed out of view in narrow windows ([patch](https://github.com/masterxq/pocket-debs/blob/main/konlineaccounts/patches/0003-kcm-open-the-requested-page-also-when-already-shown-.patch))
- The Add button of the Nextcloud setup was out of view in small windows or with the on-screen keyboard ([patch](https://github.com/masterxq/pocket-debs/blob/main/konlineaccounts/patches/0004-nextcloud-add-with-Enter-keep-the-button-below-the-f.patch))
- The Nextcloud setup never showed the error for a server that does not answer as Nextcloud ([patch](https://github.com/masterxq/pocket-debs/blob/main/konlineaccounts/patches/0004-nextcloud-add-with-Enter-keep-the-button-below-the-f.patch))
- A cancelled account setup left a nameless "undefined" account behind ([patch](https://github.com/masterxq/pocket-debs/blob/main/konlineaccounts/patches/0005-AccountBuilder-keep-a-new-account-out-of-the-configu.patch))
- The daemon registered a null object for accounts whose provider could not be loaded ([patch](https://github.com/masterxq/pocket-debs/blob/main/konlineaccounts/patches/0005-AccountBuilder-keep-a-new-account-out-of-the-configu.patch))
- The account chooser said there were no suitable accounts when the only one was already used by the application ([patch](https://github.com/masterxq/pocket-debs/blob/main/konlineaccounts/patches/0006-Account-chooser-show-the-accounts-the-application-al.patch))

## PowerDevil
- After a wakeup without user input the automatic suspend never came again until the next input (KDE bug 524577) ([patch](https://github.com/masterxq/pocket-debs/blob/main/powerdevil/patches/0001-idle-timeouts-restart-without-user-input.patch))
- After logind rejected a suspend on idle, the automatic suspend never came again ([patch](https://github.com/masterxq/pocket-debs/blob/main/powerdevil/patches/0001-idle-timeouts-restart-without-user-input.patch))
- Every suspend was delayed by about 80 ms by a helper that only matters for s2idle ([patch](https://github.com/masterxq/pocket-debs/blob/main/powerdevil/patches/0002-wakeup-count-helper-for-s2idle-only.patch))
- Detection of the wakeup source never matched on systems where systemd suspends ([patch](https://github.com/masterxq/pocket-debs/blob/main/powerdevil/patches/0003-wakeup-types-declared-in-udev.patch))
- Wakeup sources with the same name overwrote each other's counts, so wakeups were attributed wrongly ([patch](https://github.com/masterxq/pocket-debs/blob/main/powerdevil/patches/0003-wakeup-types-declared-in-udev.patch))
- A screen locked before PowerDevil started was treated as unlocked (wrong display timeout, inhibitions honoured on the lock screen) ([patch](https://github.com/masterxq/pocket-debs/blob/main/powerdevil/patches/0005-screen-locker-state-read-at-start.patch))
- The display turning off on idle did not lock the screen, so the power button could show an unlocked session ([patch](https://github.com/masterxq/pocket-debs/blob/main/powerdevil/patches/0007-display-idle-off-locks-the-screen.patch))

## Plasma Phonebook
- The left button of the double action button failed at runtime because of a typo ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-phonebook/patches/0005-DoubleActionButton-fix-the-display-mode-of-the-left-.patch))
- Every action button and bottom drawer logged a ReferenceError ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-phonebook/patches/0006-components-fix-reference-errors-in-the-action-button.patch))
- Deleting a person merged from several contacts deleted nothing ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-phonebook/patches/0007-DetailPage-delete-every-contact-of-a-merged-person.patch))
- The footer separator of the contact editor logged a reference error on every layout change ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-phonebook/patches/0010-AddContactPage-fix-the-reference-error-of-the-footer.patch))
- The separator of the bottom drawer used anchors inside a layout ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-phonebook/patches/0016-Fix-the-drawer-separator-anchors-and-the-plugin-id-i.patch))
- The KPeople action plugin declared an id that differs from its file name ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-phonebook/patches/0016-Fix-the-drawer-separator-anchors-and-the-plugin-id-i.patch))
- Contacts with a title were sorted under the title ("Professor ..." under P) ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-phonebook/patches/0020-ContactsPage-sort-by-name-without-titles-given-name-.patch))

## Plasma Network Management
- Enabling mobile data silently did nothing when no usable connection or no NetworkManager device existed for the modem ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-nm/patches/0001-cellular-several-modems-sim-slot-icon-data-modem.patch))
- The operator was shown as a numeric network code when the network sent no name ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-nm/patches/0001-cellular-several-modems-sim-slot-icon-data-modem.patch))
- The next tap on the mobile data switch was ignored after a change ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-nm/patches/0002-kcm-cellularnetwork-data-sim-names-icons.patch))
- The mobile data state did not update when WWAN was enabled or disabled ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-nm/patches/0005-cellular-state-of-the-mobile-data-connection-of-a-modem.patch))
- Signals of the modem's NetworkManager device were connected once more on every device change ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-nm/patches/0005-cellular-state-of-the-mobile-data-connection-of-a-modem.patch))
- Settings and shell crashed when ModemManager removed a modem (SIM pulled, SIM swap, inhibited device) ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-nm/patches/0006-cellular-follow-modems-one-by-one-never-without-modem-interface.patch))

## Plasma Dialer
- After ModemManager restarts each call was announced and deleted several times, and modem objects leaked ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-dialer/patches/0005-modem-daemon-connect-to-each-modem-once.patch))
- The microphone was muted at login and the call screen showed its state at random ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-dialer/patches/0009-daemon-follow-the-microphone-state-of-callaudiod.patch))
- On a locked phone the shell never learned about an incoming call, so it could neither vibrate nor show the call on the lock screen ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-dialer/patches/0010-daemon-ringing-notification-also-on-the-lock-screen.patch))
- Renamed, renumbered or deleted contacts kept their old name in calls until the daemon restarted ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-dialer/patches/0011-telephony-look-numbers-up-through-the-data-sources.patch))
- The IMEI sheet was built at start and logged a binding loop ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-dialer/patches/0016-dialer-create-the-IMEI-sheet-when-it-is-first-shown.patch))

## Kirigami
- Going back from a layer also went back in the page behind it ([patch](https://github.com/masterxq/pocket-debs/blob/main/kf6-kirigami/patches/0001-pagerow-goback-accept-event-when-page-handles-back.patch))
- The back button of a page header could quit the application on mobile ([patch](https://github.com/masterxq/pocket-debs/blob/main/kf6-kirigami/patches/0001-pagerow-goback-accept-event-when-page-handles-back.patch))
- Every layer push, pop or replace logged conflicting anchors and the replace transition could not move the page ([patch](https://github.com/masterxq/pocket-debs/blob/main/kf6-kirigami/patches/0004-pagerow-no-anchors-on-initial-layer-item.patch))
- A focused text field could end up behind the on-screen keyboard when the window became lower ([patch](https://github.com/masterxq/pocket-debs/blob/main/kf6-kirigami/patches/0005-scrollablepage-keep-the-focused-item-visible.patch))
- Pages logged a TypeError while the footer tool bar loaded ([patch](https://github.com/masterxq/pocket-debs/blob/main/kf6-kirigami/patches/0006-page-no-typeerror-while-the-footer-loads.patch))
- A fast oblique swipe sideways between pages neither turned the page nor scrolled the list ([patch](https://github.com/masterxq/pocket-debs/blob/main/kf6-kirigami/patches/0007-columnview-swipe-along-the-larger-component.patch))

## feedbackd
- Ending one LED feedback turned the LED off while another feedback was still running on it ([patch](https://github.com/masterxq/pocket-debs/blob/main/feedbackd/patches/0001-leds-highest-priority-pattern-restore-the-next.patch))
- A constant LED light did not replace a running blink pattern ([patch](https://github.com/masterxq/pocket-debs/blob/main/feedbackd/patches/0001-leds-highest-priority-pattern-restore-the-next.patch))
- Event vibrations were dropped while a short haptic pattern was running, although events take priority ([patch](https://github.com/masterxq/pocket-debs/blob/main/feedbackd/patches/0002-manager-haptic-and-sound-by-priority-events-before-haptic-interface.patch))
- A suspend cut vibrations short and could leave the motor running ([patch](https://github.com/masterxq/pocket-debs/blob/main/feedbackd/patches/0005-manager-no-suspend-while-a-vibration-runs.patch))
- A blinking LED froze lit or dark while the system slept ([patch](https://github.com/masterxq/pocket-debs/blob/main/feedbackd/patches/0006-leds-run-the-pattern-in-the-led-controller.patch))

## callaudiod
- The speaker button had no effect when speaker and earpiece are separate card profiles (PipeWire, PulseAudio 17 and later) ([patch](https://github.com/masterxq/pocket-debs/blob/main/callaudiod/patches/0001-cad-pulse-switch-the-speaker-through-the-card-profile.patch))
- With WirePlumber newer than 0.5.10 the speaker and mute state of a call carried over into the next call ([patch](https://github.com/masterxq/pocket-debs/blob/main/callaudiod/patches/0002-cad-pulse-do-not-bring-the-voice-call-profile-back-at-the-end-of-a-call.patch))
- Clients that read the state right after startup saw "microphone off" and muted the microphone at every login ([patch](https://github.com/masterxq/pocket-debs/blob/main/callaudiod/patches/0003-cad-pulse-follow-the-mute-state-of-the-source.patch))
- Unmuting was skipped while the microphone stayed muted by the session manager or another client ([patch](https://github.com/masterxq/pocket-debs/blob/main/callaudiod/patches/0003-cad-pulse-follow-the-mute-state-of-the-source.patch))

## Spacebar
- A message being sent had an empty date section and logged "Invalid argument passed to formatDate()" ([patch](https://github.com/masterxq/pocket-debs/blob/main/spacebar/patches/0002-spacebar-choose-the-sim-of-a-message.patch))
- Renamed, renumbered or deleted contacts kept their old name in chats ([patch](https://github.com/masterxq/pocket-debs/blob/main/spacebar/patches/0004-telephony-look-numbers-up-through-the-data-sources.patch))
- The hint that there are no contacts with phone numbers stayed after the contacts arrived ([patch](https://github.com/masterxq/pocket-debs/blob/main/spacebar/patches/0006-spacebar-open-a-participant-in-the-contacts-applicat.patch))
- The letter bar of the contact list logged a TypeError ([patch](https://github.com/masterxq/pocket-debs/blob/main/spacebar/patches/0006-spacebar-open-a-participant-in-the-contacts-applicat.patch))

## KPeople
- With two writable data sources every new contact was created twice ([patch](https://github.com/masterxq/pocket-debs/blob/main/kf6-kpeople/patches/0001-PersonPluginManager-add-a-new-contact-to-one-data-so.patch))
- Adding and deleting contacts did nothing unless the plugins had been loaded by another call ([patch](https://github.com/masterxq/pocket-debs/blob/main/kf6-kpeople/patches/0001-PersonPluginManager-add-a-new-contact-to-one-data-so.patch))
- Avatars were loaded from Qt Quick's loader thread, using the non-thread-safe data sources from two threads ([patch](https://github.com/masterxq/pocket-debs/blob/main/kf6-kpeople/patches/0005-AvatarImageProvider-read-the-photo-in-the-applicatio.patch))

## GStreamer (V4L2 stateless decoders)
- H.264 field pairs at the end of a stream were output before the second field was decoded, with wrong lines ([patch](https://github.com/masterxq/pocket-debs/blob/main/gst-plugins-bad1.0/patches/0001-v4l2codecs-h264-wait-for-the-second-field.patch))
- MPEG-2 quant matrices of an earlier quant matrix extension were lost ([patch](https://github.com/masterxq/pocket-debs/blob/main/gst-plugins-bad1.0/patches/0002-codecs-mpeg2decoder-keep-earlier-quant-matrix-extensions.patch))
- MPEG-2 pictures after a repeated sequence header were dequantised with stale matrices ([patch](https://github.com/masterxq/pocket-debs/blob/main/gst-plugins-bad1.0/patches/0003-v4l2codecs-mpeg2-reset-quantisation-matrices-on-every-sequence-header.patch))

## KScreenLocker
- A lock screen with an open prompt reported a failed unlock after every sleep without any input ([patch](https://github.com/masterxq/pocket-debs/blob/main/kscreenlocker/patches/0001-greeter-keep-the-conversation-across-sleep.patch))
- The greeter hung on exit while a fingerprint check was pending, leaving the session locked with a black screen ([patch](https://github.com/masterxq/pocket-debs/blob/main/kscreenlocker/patches/0002-greeter-exit-on-sigterm-without-waiting-for-pam.patch))

## Dolphin
- The folder context menu (Paste, Create New, ...) could not be opened by touch ([patch](https://github.com/masterxq/pocket-debs/blob/main/dolphin/patches/0001-kitemviews-context-menu-on-touch-hold-on-background.patch))

## KDAV
- Every CardDAV address book was treated as writable, read-only ones included ([patch](https://github.com/masterxq/pocket-debs/blob/main/kf6-kdav/patches/0001-CardDAV-request-the-current-user-privilege-set-of-ad.patch))

## KDE CLI Tools
- plasma-open-settings dropped the module arguments on phones, so links opened the module without the requested page ([patch](https://github.com/masterxq/pocket-debs/blob/main/kde-cli-tools/patches/0001-plasma-open-settings-pass-the-module-arguments-to-pl.patch))

## Layer Shell Qt
- State changes of a shown layer surface waited for an unrelated repaint, delaying keyboard focus ([patch](https://github.com/masterxq/pocket-debs/blob/main/layer-shell-qt/patches/0001-commit-state-changes-of-a-shown-layer-surface.patch))

## PipeWire
- Stream-restore entries without a channel map could not be written back, so changing e.g. the mute state of the event role failed ([patch](https://github.com/masterxq/pocket-debs/blob/main/pipewire/patches/0001-pulse-server-stream-restore-channel-map-for-entries-without-one.patch))

## Plasma Settings
- Switching between the narrow and the wide layout dropped the pages a settings module had opened ([patch](https://github.com/masterxq/pocket-debs/blob/main/plasma-settings/patches/0001-pass-arguments-to-the-settings-module.patch))

## Qt
- Text fields in Qt WebEngine pages showed no on-screen keyboard on Wayland ([patch](https://github.com/masterxq/pocket-debs/blob/main/qt6-base/patches/0004-wayland-enable-text-input-when-the-focus-object-starts-accepting-input.patch))
- After a tap or a swipe the item under the finger stayed hovered, and a tooltip bound to it stayed open; during a swipe every entry the finger passed lit up as under a mouse cursor ([patch](https://github.com/masterxq/pocket-debs/blob/main/qt6-declarative/patches/0001-quick-a-touch-point-does-not-hover.patch))
- A slightly curved swipe up a list inside a sideways view turned the page, a slider in a scrolling page moved instead of the page, and a tap with a rolling fingertip became a swipe ([patch](https://github.com/masterxq/pocket-debs/blob/main/qt6-declarative/patches/0002-quick-decide-the-direction-of-a-drag-by-its-angle.patch))
- The list entry a swipe started on flashed in its pressed colour ([patch](https://github.com/masterxq/pocket-debs/blob/main/qt6-declarative/patches/0003-abstractbutton-show-a-touch-press-in-a-flickable-as-down-after-a-moment.patch))
