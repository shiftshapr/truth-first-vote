# Agent notes: truthfirst.vote

<!-- BEGIN:nextjs-agent-rules -->
This is Next.js 16. APIs and conventions differ from older versions: read the relevant guide in
`node_modules/next/dist/docs/` before writing code, and heed deprecation notices.
<!-- END:nextjs-agent-rules -->

- Started from Bridgit-DAO/coordination-summit (2026-11-04). Sign-in is the estate's Web3Auth + Gov Hub flow
  (`src/lib/web3auth-*`, `src/lib/auth-*`, `src/app/api/auth/*`); keep it in step with that app rather than diverging.
  CSS classes keep the `cs-` prefix; colours are Truth First's (`src/app/globals.css`).
- Product framing and the rules on money, endorsements and contested claims are kept privately
  (shiftshapr/scripts, `truth-first-vote-private/FRAMING.md`). Read them before changing copy or game rules.
- Everyone who plays signs in: points need an identity.
- Data: Postgres tables prefixed `tf_`, schema in `src/lib/db.ts`. Delete test data only by the exact ids you created.
- Ship by PR into `staging` (box #2 pull-deploys it); only the owner releases `staging` to `main` (box #1).
  Never work in the deploy checkouts (`~/truthfirst-vote-staging`, `~/.pull-deploy-src/`).
