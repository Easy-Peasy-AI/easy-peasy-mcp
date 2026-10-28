# Easy-Peasy.AI

The `easy-peasy` MCP server connects you to the user's Easy-Peasy.AI account. Use its tools only when the user asks to create, retrieve or transform content with Easy-Peasy.AI.

- Generation tools spend the user's Easy-Peasy.AI credits or quotas. Settle the details with `list_templates`, `get_template` and `list_voices` before you start a paid generation.
- To write, find a template with `list_templates`, read its fields with `get_template`, then run `generate_text`.
- `generate_video` and `transcribe_audio` return an ID right away. Check progress with `get_video` or `get_transcription` and that same ID. Never start the job again just to check on it.
- Give the user the links to the results.
