# Copy .env.example to .env

Unix (Linux / macOS / Git Bash)
```bash
cp .env.example .env
```

Windows Command Prompt
```cmd
copy .env.example .env
```

PowerShell
```powershell
Copy-Item .env.example .env
```

## Security warning: `compare.py` runs untrusted code

`server/services/compare.py` extracts C code from raw LLM responses, compiles it,
and executes both the original (obfuscated, third-party) programs and the
LLM-generated programs directly as the current user. There is no sandbox, only a
5 second timeout. The generated code has not been reviewed and could read files
(such as your `.env` with API keys), modify or delete files, or use the network.

Only run `compare.py` inside a disposable VM or container with no network access
(e.g. `docker run --network none ...`) and keep `.env` and any other credentials
outside every path visible to that environment.
