## Founder-requested releases for dint-scan

For a routine release, the authenticated founder's explicit “deploy it” for the
identified change is the release decision. Proceed through verification and
deployment. Do not add a Dashboard link, second reviewer, signed receipt or
coordination handoff to the direct release path. Never invoke GitHub Actions.
Keep automated workflows disabled and new workflows manual only.

- Fetch the production ref, isolate the requested diff and verify the exact commit.
  Keep unrelated changes out and respect active holds and platform access controls.
- Run the applicable regression suites locally or on existing authorized infrastructure,
  including relevant checks from disabled workflows. Preserve security, signing,
  tenant isolation and data protections. Use scoped credentials.
- Local checks include `npm run test`.
- Verify the app identifier, release channel and native signing configuration before using the platform release process. Preserve store review requirements.
- Record the previous release and rollback steps before switching. Verify health
  and the requested behavior after deployment. Restore only the affected target
  on failure if it still serves this release. Record the commit and result.
- Report concrete blockers with their source. Separate DNS changes, destructive
  migrations, billing, identity grants and business approvals stay separately scoped.
