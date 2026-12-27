# Muse Agent Architecture V3.1.1

## Install for the current Muse Code user

From a terminal:

\`\`\`bash
git clone https://github.com/Vortains/engineering-skills.git
cd engineering-skills
unzip -q muse-agent-architecture/muse-agent-architecture-v3.1.1-plugin.zip -d muse-agent-architecture/plugin
muse plugins validate ./muse-agent-architecture/plugin
muse plugins install ./muse-agent-architecture/plugin --scope user
muse plugins inspect muse-agent-architecture
\`\`\`

## Review before approving the always-on hook

Inspect the script:

\`\`\`bash
sed -n '1,160p' ./muse-agent-architecture/plugin/hooks/inject-core-context.sh
\`\`\`

Then test it (the package includes a local smoke test):

\`\`\`bash
cd ./muse-agent-architecture/plugin
python3 tests/test_hook.py
\`\`\`

Approve only after reviewing the script and test result:

\`\`\`bash
muse plugins approve plugin:muse-agent-architecture:hook:inject-core-context
muse plugins inspect muse-agent-architecture
\`\`\`

Start a new Muse Code session after approval. The hook runs on every \`UserPromptSubmit\` event. The four skills become available at user scope; use the core principles by default and load specialist skills when relevant.

## Safety and limitations

The hook only reads and discards the hook input, then emits a fixed JSON context payload. It does not invoke tools, use the network, write files or mutate state. Nevertheless, plugin hooks execute outside the model sandbox and should be reviewed before approval.

The package does not implement persistent deduplication storage, task lease/fencing enforcement, or cryptographic agent-message authentication. The skill specifications must not be mistaken for runtime enforcement.
