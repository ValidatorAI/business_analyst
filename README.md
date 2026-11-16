# business_analyst — Hermes profile distribution

Generated 2026-11-16T16:21:30+03:30 from /home/siavash/.hermes/profiles/business_analyst by to-profile-dist.sh.

Install on any machine:
    hermes profile install <this-repo-git-url>
    cp ~/.hermes/profiles/business_analyst/.env.EXAMPLE ~/.hermes/profiles/business_analyst/.env   # fill keys, chmod 600
    hermes -p business_analyst chat -Q -q "reply with exactly: PROFILE-OK"

Iterate: edit the files here, bump version in distribution.yaml, push; then on each machine:
    hermes profile update business_analyst
User data (memories, sessions, .env, auth) is never overwritten by updates;
config.yaml is preserved unless --force-config.
