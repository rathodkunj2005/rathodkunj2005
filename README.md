<picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg"><img src="assets/header-light.svg" alt="Kunj Rathod" width="100%"></picture>

I build local-first AI tools for the Mac and take language models apart to see why they fail. I study CS at the University of Utah, interned on Microsoft Fabric, and join Microsoft full-time in January 2027.

[kunjrathod.com](https://kunjrathod.com) · [Resume](https://kunjrathod.com/resume) · [LinkedIn](https://www.linkedin.com/in/rathodkunj/) · [Substack](https://kunjrathod.substack.com) · [Email](mailto:rathodkunj2005@gmail.com)

## Building

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/anurupkumar18/FNDR"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/fndr-dark.svg"><img src="assets/fndr-light.svg" alt="A row of past windows with one found by search" width="100%"></picture></a>
      <p><strong><a href="https://github.com/anurupkumar18/FNDR">FNDR</a></strong><br>Searchable memory of what you did on your Mac. Capture, OCR, embeddings and search run on the device. Rust, Tauri, LanceDB. Team capstone.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://delegate.wtf"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/delegate-dark.svg"><img src="assets/delegate-light.svg" alt="A task board shared by a person and AI agents" width="100%"></picture></a>
      <p><strong><a href="https://delegate.wtf">Delegate</a></strong><br>A native Mac workspace for your own tasks and your AI agents. Developer preview.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/rathodkunj2005/striptile"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/striptile-dark.svg"><img src="assets/striptile-light.svg" alt="A row of windows sliding past one display" width="100%"></picture></a>
      <p><strong><a href="https://github.com/rathodkunj2005/striptile">StripTile</a></strong><br>A free macOS window manager that keeps every window in one sliding row. Four fingers move along it. Swift.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/anurupkumar18/AccessLens"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/accesslens-dark.svg"><img src="assets/accesslens-light.svg" alt="One slide reaching students as large type, captions and alt text" width="100%"></picture></a>
      <p><strong><a href="https://github.com/anurupkumar18/AccessLens">AccessLens</a></strong><br>Live captions and alt text that keep students in step with the instructor's screen. First place, Minds &amp; Machines 2026, team of five.</p>
    </td>
  </tr>
</table>

## Research

- **[Refusal features in Qwen2.5](https://github.com/rathodkunj2005/refusal-feature-interp)**: amplifying one sparse feature family raised refusal of unsafe prompts from 0.80 to 0.85. Suppressing the top over-refusal family did not make the model more helpful.
- **[MEMROT](https://github.com/rathodkunj2005/memrot)**: what breaks inside Gemma-2-2B when it has to find a memory in a filling context window. One model, one seed so far.
- **Video Mind Palace**: an embodied question-answering agent that queries video directly instead of building a scene graph. 31–57% less inference time per query, at some cost in accuracy.

## Open source

| Project | Merged |
| --- | --- |
| [Deno](https://github.com/denoland/deno) | [Update signature verification](https://github.com/denoland/deno/pull/36152), [XML and SVG formatting from stdin](https://github.com/denoland/deno/pull/36149), [`Storage` constructor name](https://github.com/denoland/deno/pull/35944) |
| [dpdata](https://github.com/deepmodeling/dpdata) | [Atom order in type mapping](https://github.com/deepmodeling/dpdata/pull/1007), [Psi4 input method](https://github.com/deepmodeling/dpdata/pull/1006) |
| [VibeDrift](https://github.com/VibeDrift/VibeDrift) | [False imports in the dependency scan](https://github.com/VibeDrift/VibeDrift/pull/30) |

In review: [Apple coreai-models](https://github.com/apple/coreai-models/pull/597), [Kubernetes](https://github.com/kubernetes/kubernetes/pull/140484), [Hugging Face Diffusers](https://github.com/huggingface/diffusers/pulls/rathodkunj2005).

## Open question

Can you tell from a model's internal circuits whether it will generalize to a task it has never seen? If you work on this, [write to me](mailto:rathodkunj2005@gmail.com).
