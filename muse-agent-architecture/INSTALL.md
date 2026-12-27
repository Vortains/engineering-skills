# Install Muse Agent Architecture V3.1.1

The package is in the `feat/muse-agent-architecture-v3.1.1` branch of `Vortains/engineering-skills` pending review/merge into `main`.

```bash
git clone https://github.com/Vortains/engineering-skills.git
cd engineering-skills
git checkout feat/muse-agent-architecture-v3.1.1
unzip -q muse-agent-architecture/muse-agent-architecture-v3.1.1-plugin.zip -d muse-agent-architecture/plugin
muse plugins validate ./muse-agent-architecture/plugin
muse plugins install ./muse-agent-architecture/plugin --scope user
muse plugins inspect muse-agent-architecture
```

## Review and test the always-on hook

```bash
sed -n '1,160p' ./muse-agent-architecture/plugin/hooks/inject-core-context.sh
muse plugins hook test plugin:muse-agent-architecture:hook:inject-core-context --fixture ./muse-agent-architecture/plugin/tests/fixtures/user-prompt-submit.json --json
```

Approve only after inspecting the script and successful hook-test result:

```bash
muse plugins approve plugin:muse-agent-architecture:hook:inject-core-context
muse plugins inspect muse-agent-architecture
```

Start a new Muse Code session after approval. The hook injects a short core policy on each `UserPromptSubmit`. The three specialist skills are enabled and available at user scope but should be loaded only when relevant.

## What “always used” means

Muse skills are available to the user across projects; full skill bodies are loaded when relevant. The approved `UserPromptSubmit` hook makes the lightweight core policy available on every submitted prompt. This avoids wasting context by forcing all specialist procedures into every conversation.

## Runtime limitations

V3.1.1 still does not implement persistent deduplication storage, lease/fencing enforcement, or cryptographic inter-agent message authentication. These are explicitly documented as not implemented. Schema validity is not runtime enforcement.
