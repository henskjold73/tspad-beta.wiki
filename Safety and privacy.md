# Safety and privacy

**Writes are guarded.** New Connections start on Read. Read is enforced by the database where the login can't write, and by rolling every Run back otherwise. Dry runs writes and rolls them back. Write asks you to commit or roll back before anything is kept.

**Nothing is sent in the background.** Update checks and other network features are off until you switch them on in Settings, and TsPad never prompts or hints about them elsewhere.

**Passwords stay on your computer**, in the operating system's keychain. On Linux without a keyring TsPad won't save a password at all.

**The Activity log** records what TsPad did and how long it took, never your Queries, results or passwords. It stays on your computer.

The one way data can leave through TsPad is an [[Assistants|Assistant]], which is why that is opt-in per Connection.
