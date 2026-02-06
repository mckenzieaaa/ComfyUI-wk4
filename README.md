# ComfyUI-wk4
<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/b6c619e7-54c7-4e5a-9f35-94a2c500e5db" />
<img width="2432" height="1313" alt="image" src="https://github.com/user-attachments/assets/c65180b6-7745-4b38-aa5d-c05f6bed91b9" />
<img width="2556" height="1870" alt="image" src="https://github.com/user-attachments/assets/1cce174f-4535-46c9-8b90-aaa4bac0dbab" />
<img width="2536" height="1853" alt="image" src="https://github.com/user-attachments/assets/e497c51d-e21e-4cf3-97d5-c56f69a86399" />
LM Studio 0.4.1 - Release Notes
Build 1

New: Anthropic API compatibility endpoint: /v1/messages
Use Claude Code with LM Studio 👾
Added a new "Deep Dark" theme option for the UI
Added --parallel <N> flag to lms load command to allow loading a model with specified number of max parallel predictions
[Mac] Fixed "kernel_mul_mv_bf16_f32_4 was not found in the library" bug on model load
Fixed a bug where lms chat cannot use non-ASCII characters
Fixed a bug where UI will sometimes crash after a loaded model is removed
Fixed a bug where LM Studio sometimes creates multiple backups for model index cache
Fixed responsive handling of chat terminal icons
Fixed a bug causing UI to crash with "Cannot read properties of null"
Fixed a bug to persist expanded config section choices across sessions
Fixed a bug in splitting and collapsing panes, and replacing chat tabs
Fixed a bug where Codex would encounter errors when unsupported tools were passed to LM Studio
Fixed a bug where the model loader would sometimes not populate with correct override model default values
Fixed a bug where input_tokens and cached_tokens were sometimes reported incorrectly in /v1/responses API
Fixed edge cases in which Developer Mode wouldn't turn on automatically when updating 0.3 -> 0.4

<img width="3839" height="2158" alt="image" src="https://github.com/user-attachments/assets/35ee6c54-416b-48d2-ba9c-2ab221d02dd5" />
<img width="3839" height="2159" alt="image" src="https://github.com/user-attachments/assets/2a57b072-9d01-4247-8bf6-2c7dbbb3acc0" />
