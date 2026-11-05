# Local fix: single-writer daemon for hooks (set up once per machine)

**Why:** on 2026-10-28 the palace's vector (HNSW) index was corrupted. Two
processes wrote at the same moment while a session was closing: the MCP server
was shutting down and a hook was saving a diary entry from its own process.
Search lost ~99% of drawers until a `repair --mode from-sqlite` rebuild.

**The fix has two halves:**

1. **In this repo (arrives with `git pull`):** `mempal_save_hook.sh` and
   `mempal_precompact_hook.sh` pass `--daemon` to `mempalace mine`, so hook
   mines are queued through the single-writer daemon. `--daemon` starts the
   daemon if it is down and never falls back to a direct write.
2. **Per machine (NOT in git — do these by hand on every machine):**
   - set `"hooks": {"daemon": true}` in `~/.mempalace/config.json`, which routes
     the hook diary checkpoint and transcript ingest through the daemon;
   - keep the daemon running from login, so those paths never fall back to
     direct writes.

Skipping the per-machine half leaves the diary-write collision in place.

---

## Windows

1. Fully quit Claude Code and the Claude desktop app from the system tray
   (right-click → Quit), so no MemPalace server holds the palace.
2. In a standalone PowerShell:

   ```powershell
   cd $HOME\mempalace
   git pull --ff-only origin main
   ```

3. Turn on hook daemon routing. This keeps the rest of `config.json` and makes
   a backup first:

   ```powershell
   $c = "$HOME\.mempalace\config.json"; Copy-Item $c "$c.pre-hooks-daemon"
   & "$HOME\mempalace\.venv\Scripts\python.exe" -c "import json,sys;p=sys.argv[1];d=json.load(open(p));d.setdefault('hooks',{})['daemon']=True;json.dump(d,open(p,'w'),indent=2)" $c
   ```

4. Register the daemon at logon. The task also re-checks every 30 minutes;
   `daemon start` does nothing if the daemon is already running.

   ```powershell
   $pyw = "$HOME\mempalace\.venv\Scripts\pythonw.exe"; $a = New-ScheduledTaskAction -Execute $pyw -Argument "-m mempalace daemon start" -WorkingDirectory $HOME; $t1 = New-ScheduledTaskTrigger -AtLogOn -User "$env:USERDOMAIN\$env:USERNAME"; $t2 = New-ScheduledTaskTrigger -Once -At (Get-Date).Date.AddMinutes(1) -RepetitionInterval (New-TimeSpan -Minutes 30); $s = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -StartWhenAvailable -MultipleInstances IgnoreNew -ExecutionTimeLimit (New-TimeSpan -Minutes 5); Register-ScheduledTask -TaskName "MemPalace Daemon" -Action $a -Trigger @($t1,$t2) -Settings $s
   ```

5. Start the daemon now and verify (see **Verify** below):

   ```powershell
   & "$HOME\mempalace\.venv\Scripts\python.exe" -m mempalace daemon start
   ```

## macOS / Linux

1. Quit Claude Code / the Claude app.
2. Set two paths for this machine. Every later step uses them, so run the
   steps in the same terminal window.

   - `REPO` is the checkout your Claude Code hooks run from. It may not be
     `~/mempalace`. To find it, look for `mempal_save_hook.sh` in the hook
     commands in `~/.claude/settings.json`.
   - `PY` is the Python that has MemPalace installed. To find it, read the
     first line of the `mempalace` command: `head -1 "$(command -v mempalace)"`.

   ```bash
   grep -o '/[^" ]*/hooks/mempal_save_hook.sh' ~/.claude/settings.json
   head -1 "$(command -v mempalace)"
   ```

   Then set both. For example, a standard install:

   ```bash
   REPO=~/mempalace
   PY=~/mempalace/.venv/bin/python
   ```

   And a Mac where MemPalace lives in its own virtual environment:

   ```bash
   REPO=~/MacDev/companies/legg-ai-ops/mempalace
   PY=~/.mempalace-venv/bin/python3
   ```

3. Pull the fix. If more than one checkout exists, pull each one.

   ```bash
   cd "$REPO" && git pull --ff-only origin main
   ```

   The fix only changes the two hook scripts, so the installed package does
   not need reinstalling. Confirm that it accepts the flag:
   `"$PY" -m mempalace mine --help | grep -- --daemon`.

4. Turn on hook daemon routing:

   ```bash
   cp ~/.mempalace/config.json ~/.mempalace/config.json.pre-hooks-daemon
   "$PY" -c "import json,sys;p=sys.argv[1];d=json.load(open(p));d.setdefault('hooks',{})['daemon']=True;json.dump(d,open(p,'w'),indent=2)" ~/.mempalace/config.json
   ```

5. **macOS:** keep the daemon running from login with a LaunchAgent. It runs at
   login, then every 30 minutes; the start is a no-op if the daemon is running.
   The heredoc writes the absolute path from `PY` into the plist.

   ```bash
   cat > ~/Library/LaunchAgents/com.mempalace.daemon.plist <<EOF
   <?xml version="1.0" encoding="UTF-8"?>
   <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
   <plist version="1.0"><dict>
     <key>Label</key><string>com.mempalace.daemon</string>
     <key>ProgramArguments</key><array>
       <string>$PY</string>
       <string>-m</string><string>mempalace</string><string>daemon</string><string>start</string>
     </array>
     <key>RunAtLoad</key><true/>
     <key>StartInterval</key><integer>1800</integer>
   </dict></plist>
   EOF
   plutil -lint ~/Library/LaunchAgents/com.mempalace.daemon.plist
   launchctl unload ~/Library/LaunchAgents/com.mempalace.daemon.plist 2>/dev/null
   launchctl load ~/Library/LaunchAgents/com.mempalace.daemon.plist
   launchctl list | grep com.mempalace.daemon
   ```

   The last line should print a `com.mempalace.daemon` row. Unloading first
   lets you rerun this step safely.

   **Linux:** run the same `"$PY" -m mempalace daemon start` from your
   session's autostart, or from a systemd user timer.

## Verify (any OS)

On Windows, use the venv's `python.exe` in place of `"$PY"`.

```bash
"$PY" -m mempalace daemon status     # "MemPalace daemon is running"
"$PY" -m mempalace repair-status     # drawers/closets divergence: 0
```

After the next hook save, the daemon's job list should show a `mine` job:

```bash
"$PY" -m mempalace daemon jobs
```

A job that failed with `LockHeldByOtherProcess` means a direct `mine` from a
session opened before the fix still held the palace. The lock refused the
second writer, which is the protection working. Once that session closes, new
saves go through.

`~/.mempalace/hook_state/hook.log` should also show "Submitted daemon job …"
or "Transcript ingest submitted to daemon" instead of a raw `MemPalace Mine` block.

**Warning:** upgrading or re-installing MemPalace can overwrite the hook
scripts. After any update, confirm that both scripts still pass `--daemon`.
