# code-aligned

With OpenSpec, I found my agent frequently came back with questions once it got into the code. This was especially common on existing projects that didn't start with OpenSpec. To address this, I added a step where the agent reviews the code it's going to work on just before apply. I've found this to be extremely useful, with the agent running into far fewer issues once it starts working.

An [OpenSpec](https://github.com/Fission-AI/OpenSpec) workflow schema that adds an **alignment** step before apply:

```
proposal → specs → design → tasks → alignment → apply
```

The alignment step checks the drafted plan, tasks included, against the actual code before anything is built. Mismatches and open questions are gathered in `alignment.md` so the maintainer can settle them in one sitting, and apply can then run through without stopping for decisions.

The other steps are the same as OpenSpec's built-in `spec-driven` schema (copied from OpenSpec 1.14.3).

## Install

OpenSpec finds schemas by folder name, so the folder must be named `code-aligned`.

To use it in all your projects:

```sh
git clone https://github.com/anotherhobby/openspec-code-aligned-schema.git \
  ~/.local/share/openspec/schemas/code-aligned
```

To use it in one project only:

```sh
git submodule add https://github.com/anotherhobby/openspec-code-aligned-schema.git \
  openspec/schemas/code-aligned
```

Check that OpenSpec finds it:

```sh
openspec schema which code-aligned
openspec schema validate code-aligned
```

## Use

Set it as the project default in `openspec/config.yaml`:

```yaml
schema: code-aligned
```

Or choose it for a single change:

```sh
openspec new change <name> --schema code-aligned
```
