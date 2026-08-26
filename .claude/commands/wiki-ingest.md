Ingest a source document into the LLM Wiki.

Usage: /wiki-ingest $ARGUMENTS

$ARGUMENTS should be the path to a file in raw/, e.g. `raw/articles/my-article.md`

Follow the Ingest Workflow defined in CLAUDE.md exactly:
1. Read the source file at the given path
2. Read wiki/index.md and wiki/overview.md for current context
3. Write wiki/sources/<slug>.md (source page format per CLAUDE.md)
4. Update wiki/index.md — add the new entry under Sources
5. Update wiki/overview.md — revise synthesis if warranted
6. Create/update entity pages (wiki/entities/) for key people, companies, projects
7. Create/update concept pages (wiki/concepts/) for key ideas and frameworks
8. Flag any contradictions with existing wiki content
9. Append to wiki/log.md: ## [today's date] ingest | <Title>
10. After completing all writes, commit and push to remote (REQUIRED — an ingest is not done until it's on GitHub):
    ```bash
    cd /workspace/wiki
    git add -A -- wiki raw tools graph
    git -c user.name=ScottClaw -c user.email=scottclaw@local commit -m "ingest: <Title> (source)"
    git push origin main
    git status -sb   # must NOT show "ahead of origin/main"
    ```
    If the push fails or the branch still reports ahead, stop and report the blocker — do not mark the ingest complete.

After completing all writes (and the push), summarize: what was added, which pages were created or updated, and any contradictions found.
