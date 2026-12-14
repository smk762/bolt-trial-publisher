# bolt-trial-publisher

Sandbox for trialling [git-bolt](https://github.com/servil-software-factory/git-bolt)'s publisher-signed tags
(`git bolt tag -s`) with a consumer that verifies them in CI: see
[bolt-trial-consumer](https://github.com/smk762/bolt-trial-consumer).

Release tags here are signed with a **throwaway** SSH key used only for this trial. Its public key is in
`bolt-trial-consumer/.github/allowed_signers`. Not for real use.
