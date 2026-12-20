# What Vocelo can do

Vocelo is a voice input app for the macOS menu bar (macOS 14 and later). Hold a key, speak, and let go: what you
said is typed into the app you are using. This page shows what you can do with it.

![The Vocelo menu under the microphone icon: Ready — ja-JP · control+shift+key 9, Start Voice Input, Grant Permissions, Open Configuration, Reload Configuration, Copy Last Transcript and Cancel Recording](images/menu.png)

- [Hold a key, speak, let go](#hold-a-key-speak-let-go)
- [See what it heard while you speak](#see-what-it-heard-while-you-speak)
- [Your voice stays on the Mac](#your-voice-stays-on-the-mac)
- [Talk without holding a key](#talk-without-holding-a-key)
- [The text goes only where you meant](#the-text-goes-only-where-you-meant)
- [Get the text back if it could not be typed](#get-the-text-back-if-it-could-not-be-typed)
- [Speak for as long as you like](#speak-for-as-long-as-you-like)
- [Set the key and the language in a file](#set-the-key-and-the-language-in-a-file)

## Hold a key, speak, let go

Click in a text field in any app, hold **Control + Shift + V**, speak, and let go of the keys. The text is typed into
that field. The microphone icon in the menu bar is filled while Vocelo is listening. Japanese is the default
language, and punctuation is added for you.

## See what it heard while you speak

While you speak, a small panel in the middle of the screen shows the text as it is recognized. The panel never takes
the focus away from the app you are typing in, and it fades out once the text has been typed.

## Your voice stays on the Mac

Vocelo uses only the speech recognition that runs on the Mac. If the language you chose cannot be recognized on the
Mac, Vocelo does not start instead of sending your voice to a server. The audio and the text are not saved to disk.
Vocelo has no network code at all.

## Talk without holding a key

Choose **Start Voice Input** in the menu to speak without holding any key. Stop with **Stop and Insert**, or by
tapping the hotkey once. The text goes to the app that was in front when you opened the menu. **Cancel Recording**
throws the recording away. Recording is also cancelled when the Mac sleeps or the screen is locked.

## The text goes only where you meant

Before typing, Vocelo checks that the same app and the same text field still have the focus. If you moved to
another app or field while it was finishing, it does not type there. It never types into a password field.

When an app does not accept the text directly, Vocelo pastes it through the clipboard and puts back what was on the
clipboard before, unless something else has changed the clipboard in the meantime.

## Get the text back if it could not be typed

If the text could not be typed, choose **Copy Last Transcript** in the menu to copy it. The last text is kept only in
memory, until Vocelo quits.

## Speak for as long as you like

You can keep speaking for minutes. Vocelo splits long speech into parts of about 40 seconds without stopping the
microphone, and joins the parts in order when you let go.

## Set the key and the language in a file

The settings are in `~/.config/vocelo/config.yaml`. Choose **Open Configuration** in the menu, edit the file, and
choose **Reload Configuration**. If the new file has a mistake, Vocelo keeps the old settings and shows the problem in
the menu.

```yaml
hotkey:
  key_code: 9                 # the physical V key
  modifiers: [control, shift] # control, shift, option, command
auto_punctuation: true
language: ja-JP               # en-US, zh-CN and so on
```

`key_code` is the physical key, not a letter, so the hotkey stays on the same key whatever keyboard layout you use
(V = 9, F = 3, Space = 49).
