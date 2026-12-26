# anything-kb

A demo knowledge base for [anything-mcp](https://github.com/seehiong/anything-mcp). It is an [Open Knowledge Format (OKF)](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md) bundle: one Markdown page per concept, with YAML frontmatter, grouped into folders. The first pages are about security, in `security/`.

With anything-mcp installed (`pip install anything-mcp`), check it and serve it from this folder:

```sh
anything-mcp --knowledge-dir . validate
anything-mcp --knowledge-dir . serve --port 8767 --reviewer "Your name"
```

Then open `http://127.0.0.1:8767/knowledge` to browse it. The MCP endpoint is `http://127.0.0.1:8767/mcp`. The `.mcp.json` here already points to it, for clients that read that file.

With `--reviewer`, each page has a box to mark it as checked. A page marked `draft` has not been checked against its sources yet. If a page is edited after it was checked, anything-mcp says so.

## Licence

The pages are licensed under [CC BY 4.0](LICENSE): you can share and change them, even commercially, if you give credit. Credit them as "anything-kb by seehiong", with a link to this repository.

The pages summarise other people's documents. Those keep their own licences, which can differ from this one. Each page names its sources.
