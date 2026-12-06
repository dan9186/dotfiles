---
name: new-go-cli
description: 'Scaffolds a new Go CLI tool following the preferred personal pattern for building CLIs. Use when asked to "create a new CLI tool", "scaffold a new CLI", "start a new go cli project", "bootstrap a new CLI", or "new cli tool named X". Creates the full skeleton: cobra + viper, goreleaser, golangci-lint, GitHub Actions, Dockerfile, config and client stubs, with testable command constructors throughout.'
---

# New Go CLI Tool Skill

Scaffold a complete, ready-to-extend Go CLI tool following a preferred personal pattern for building CLIs.

<TriggerPhrases>
- User asks to create, scaffold, or bootstrap a new CLI tool
- User says "new cli tool named X" or "start a go cli project called X"
- User wants a canonical starting point for a Go CLI
</TriggerPhrases>

<PreFlightQuestions>
Before scaffolding, confirm:
1. **Tool name** (e.g. `mytool`) — if not provided, ask
2. **Org / GitHub user** (e.g. `myorg`) — used in the module path and Docker registry
3. **Module path** — default: `github.com/{org}/{toolname}`; ask if different
4. **Target directory** — default: `~/go/src/{module}`; confirm or ask
5. **Description** — what the tool does; required for the README and root command Short field.
   - If the user provided it in their request, extract and clean it up into a single concise sentence.
   - If not provided, ask before proceeding.
   - Use this as `{description}` throughout.
</PreFlightQuestions>

<IntakeInterview>
After preflight, run a focused intake interview before scaffolding. Ask at least 6 questions
unless the request already answers them clearly.

Capture and confirm:
1. **Problem statement** — what pain this tool solves now (`{problem_statement}`)
2. **Primary users** — who runs it and in what context (`{primary_users}`)
3. **Core workflows** — 2-5 key jobs/commands users must complete (`{core_workflows}`)
4. **Inputs and outputs** — what data enters and what artifacts/results are expected
5. **Integrations** — APIs/services/auth dependencies and failure expectations (`{integration_notes}`)
6. **Operational constraints** — environment assumptions, safety needs, and rollout sensitivity (`{operational_notes}`)
7. **Initial command surface** — expected top-level subcommands to scaffold first
8. **README expectations** — any required usage, examples, or caveats to include from day one

Summarize the intake back to the user before file generation, then proceed only after confirmation.
This interview is for product and operator intent, not for low-impact naming/style choices.
</IntakeInterview>

<Process>
1. Confirm tool name, module path, and target directory
2. Complete the intake interview and confirm a concise scaffold brief
3. Detect the installed Go version:
   ```
   go version
   ```
   Parse the `X.Y` minor version from the output (e.g. `go1.24.2` → `1.24`). Use this as `{goversion}` throughout.
4. Create all files from the templates listed in `<FileTemplates>`, replacing `{toolname}` / `{TOOLNAME}` / `{org}` / `{module}` / `{goversion}` / `{description}` / `{problem_statement}` / `{primary_users}` / `{core_workflows}` / `{integration_notes}` / `{operational_notes}` throughout
5. `cd` into the new directory and run:
   ```
   go mod tidy && go mod vendor
   go fmt ./... && go vet ./... && go build . && go test ./...
   ```
6. Report the tree of created files and confirm everything builds and tests pass
</Process>

---

<DirectoryStructure>
```
{toolname}/
├── .ackrc
├── .gitignore
├── .golangci.yml
├── .goreleaser.yml
├── .github/
│   └── workflows/
│       └── build.yml
├── Dockerfile
├── LICENSE.md
├── README.md
├── forge.yaml
├── go.mod
├── main.go
├── cmd/
│   ├── root.go
│   ├── root_test.go
│   ├── version.go
│   ├── version_test.go
│   ├── completion.go
│   └── completion_test.go
├── config/
│   ├── file.go
│   └── parse.go
└── client/
    ├── client.go
    ├── clienter.go
    └── clienttest/
        └── clienttest.go
```
</DirectoryStructure>

---

<FileTemplates>
Read the template files relative to this skill directory. Copy each to the listed destination
without the `.tmpl` suffix, substituting only the placeholders listed in `<Process>`.
Preserve other syntax, including Go template directives and GitHub Actions expressions.

- `templates/main.go.tmpl` → `main.go`
- `templates/cmd/root.go.tmpl` → `cmd/root.go`
- `templates/cmd/root_test.go.tmpl` → `cmd/root_test.go`
- `templates/cmd/version.go.tmpl` → `cmd/version.go`
- `templates/cmd/version_test.go.tmpl` → `cmd/version_test.go`
- `templates/cmd/completion.go.tmpl` → `cmd/completion.go`
- `templates/cmd/completion_test.go.tmpl` → `cmd/completion_test.go`
- `templates/config/file.go.tmpl` → `config/file.go`
- `templates/config/parse.go.tmpl` → `config/parse.go`
- `templates/client/clienter.go.tmpl` → `client/clienter.go`
- `templates/client/client.go.tmpl` → `client/client.go`
- `templates/client/clienttest/clienttest.go.tmpl` → `client/clienttest/clienttest.go`
- `templates/go.mod.tmpl` → `go.mod`
- `templates/forge.yaml.tmpl` → `forge.yaml`
- `templates/.goreleaser.yml.tmpl` → `.goreleaser.yml`
- `templates/.github/workflows/build.yml.tmpl` → `.github/workflows/build.yml`
- `templates/.golangci.yml.tmpl` → `.golangci.yml`
- `templates/Dockerfile.tmpl` → `Dockerfile`
- `templates/.gitignore.tmpl` → `.gitignore`
- `templates/.ackrc.tmpl` → `.ackrc`
- `templates/README.md.tmpl` → `README.md`

**go.mod**

> After creating this file, run `go mod tidy` to resolve real versions, then `go mod vendor`.

**.goreleaser.yml**

> If the tool requires secrets baked into the binary (e.g. OAuth client credentials), add additional
> ldflags entries and the corresponding `var` declarations in `cmd/`:
> ```yaml
> - -X "{module}/cmd.clientID={{ .Env.{TOOLNAME}_CLIENT_ID }}"
> - -X "{module}/cmd.clientSecret={{ .Env.{TOOLNAME}_CLIENT_SECRET }}"
> ```

**.golangci.yml**

> The `forbidigo` rule bans bare `fmt.Print*` calls outside of `cmd/` — use `scribe` for output
> instead so verbosity is properly gated.
</FileTemplates>

<Conventions>
<ContextPropagation>
**Context propagation**

- `main` owns the signal-aware root context. Pass it to Cobra with `ExecuteContext`, and use
  `cmd.Context()` in handlers that perform context-aware work.
- Pass that context as the first argument through functions that use it, including client methods
  and their test doubles, to context-aware APIs such as HTTP requests and subprocesses. Preserve
  Cobra's required handler signatures; do not replace the caller's context with a background context.
- Do not add context to pure functions or constructors that do not use it. A cancellation check
  before synchronous file I/O can prevent starting work but does not interrupt an ongoing read or
  write.
</ContextPropagation>

<NewSubcommand>
**Adding a New Subcommand**

Each subcommand follows the constructor pattern for testability:

```go
// cmd/mycommand.go
package cmd

import (
	"fmt"
	"io"
	"os"

	"github.com/spf13/cobra"
)

func init() {
	rootCmd.AddCommand(NewMyCmd(os.Stdout))
}

func NewMyCmd(out io.Writer) *cobra.Command {
	cmd := &cobra.Command{
		Use:          "mycommand [args]",
		Short:        "Short description",
		Args:         cobra.ExactArgs(1),
		PersistentPreRun: setupClient,   // include when the command needs the API client
		RunE:         myRun(out),
	}

	cmd.SetOut(out)
	return cmd
}

func myRun(out io.Writer) func(*cobra.Command, []string) error {
	return func(cmd *cobra.Command, args []string) error {
		// ... implementation
		// Pass cmd.Context() to any context-aware operations.

		if err != nil {
			cmd.SilenceUsage = true        // suppress usage on runtime errors
			return fmt.Errorf("mycommand: %w", err)
		}

		return nil
	}
}
```

For nested subcommands (e.g. `remote add`), create a subdirectory:
```
cmd/
└── remote/
    ├── remote.go   (RemoteCmd root)
    ├── add.go
    └── remove.go
```
Register the parent in `cmd/root.go` init(), sub-commands in their own `init()` functions.
</NewSubcommand>

<OutputScribe>
**Output — Use scribe**

Use `github.com/gomicro/scribe` for all output, not bare `fmt.Print*` calls.
The `forbidigo` linter will flag `fmt.Print*` outside `cmd/` by default.
In `cmd/` files, prefer writing to the injected `io.Writer` via `cmd.Printf` / `fmt.Fprintf(out, ...)`.
</OutputScribe>

<VerboseOutput>
**Verbose output**

Gate verbose output behind `viper.GetBool("verbose")` or the scribe logger's verbose level.
</VerboseOutput>

<ErrorHandling>
**Error handling**

- Use `RunE` (not `Run`) for commands that can fail
- Set `cmd.SilenceUsage = true` before returning runtime errors to prevent cobra from printing the usage message
- Wrap errors with context: `fmt.Errorf("operation name: %w", err)`
</ErrorHandling>

<ConfigFile>
**Config file**

Lives at `~/.{toolname}/config` (YAML, mode 0600).
`config.ParseFromFile()` returns an empty `Config` without error if the file doesn't exist yet.
Add new fields to `Config` and sub-structs as needed; write-back via `c.WriteFile()`.
</ConfigFile>

<ClientInterface>
**Client interface**

Add methods to `client.Clienter` as the tool gains functionality.
The `clienttest.Client` struct must implement `Clienter` — add matching stub methods as you grow the interface.
Use `PersistentPreRun: setupClient` on any command that calls `clt`.
</ClientInterface>

<VersionInjection>
**Version injection**

The `Version` variable in `cmd/version.go` is set at build time via ldflags:
```
-X "{module}/cmd.Version=<version>"
```
`forge.yaml` injects `dev-<short-sha>` for local builds.
goreleaser injects the tag version for releases.
Anything not injected falls back to `"dev-local"`.
</VersionInjection>

<GitHubOAuth>
**Optional: GitHub OAuth auth**

If the tool authenticates with GitHub, add:
- `var clientID, clientSecret string` in `cmd/auth.go` (injected via ldflags)
- An `auth` subcommand following the OAuth device-flow pattern (see `align` or `train` in the gomicro org for reference implementations)
- Add `gomicro/trust`, `golang.org/x/oauth2`, and `google/go-github` to `go.mod`
- Update `.goreleaser.yml` to inject `clientID` / `clientSecret`
- Update `.github/workflows/build.yml` env section with the secret names
</GitHubOAuth>
</Conventions>
