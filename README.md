<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.png">
    <img src="docs/images/banner-light.png" width="820" alt="Academic Claims Prototype: Defines WPF windows for login, registration, lecturers, coordinators, academic managers and claims.">
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-512bd4?logo=dotnet&logoColor=white" alt=".NET">
  <img src="https://img.shields.io/badge/WPF-6e7681" alt="WPF">
</p>

<p align="center">
  <a href="#see-it-in-action">See it in action</a> ·
  <a href="#main-features">Features</a> ·
  <a href="#build-and-run">Build and run</a>
</p>

Defines WPF windows for login, registration, lecturers, coordinators, academic managers and claims.

## See it in action

<table>
  <tr>
    <td align="center" width="100%"><img src="docs/screenshots/registration.png" width="640" alt="Registration: The only window with content so far. The login, lecturer, coordinator, manager and claims windows exist but are still blank."></td>
  </tr>
  <tr>
    <td align="center"><b>Registration.</b> The only window with content so far. The login, lecturer, coordinator, manager and claims windows exist but are still blank.</td>
  </tr>
</table>

<details>
<summary><b>About these pictures</b></summary>

- The pictures come from the real program, run on a separate hidden desktop with sample input.

</details>

## Main features

Defines WPF windows for login, registration, lecturers, coordinators, academic managers and claims.

Windows are UI scaffolding; authentication and claim processing are not implemented.

## Build and run

Install a .NET SDK compatible with the target framework listed in the technical notes. Windows is required. Clone the repository and run commands from its root.

### Restore dependencies

```powershell
dotnet restore "ClassApplicationExample/ClassApplicationExample.csproj"
```

Declared dependencies:

Only framework-provided libraries are declared.

### Build

```powershell
dotnet build "ClassApplicationExample/ClassApplicationExample.csproj"
```

### Tests

No automated test project is included. A successful build is not a functional test.

### Run

```powershell
dotnet run --project "ClassApplicationExample/ClassApplicationExample.csproj" --no-launch-profile
```

<details>
<summary><b>Technical notes</b></summary>

### Technology and architecture

- Language: C#.
- Framework: WPF.
- Application type: Windows desktop application.
- Target framework(s): net8.0-windows.
- Build system: .NET SDK / MSBuild.

The entry point and supporting classes implement the behavior directly; no separate backend is included.

Entry points: `ClassApplicationExample/App.xaml`, `ClassApplicationExample/App.xaml.cs`.

### Important structure

- `ClassApplicationExample.sln`
- `ClassApplicationExample/ClassApplicationExample.csproj`

### Environment and local configuration

No required environment variables are read by the implemented code.

Example (PowerShell):

```powershell
# No secret configuration required for this sample.
```

### Database, datasets and external systems

No external dataset or database is required; sample data is defined in source.

### Verification

Build passed but no meaningful tests exist. Verified on Windows on 2026-09-10 using the declared project files. No automated test suite was present; compilation alone does not prove runtime behavior.

### Security and privacy

Original Git metadata, build output, dependency caches, user settings, deployment profiles and private signing material are excluded. Machine-specific configuration, embedded credentials and personal identifiers were removed or replaced where present. Required source, designer resources, migrations and assets remain in their original relative structure except privacy-safe identifier substitutions and companion-test grouping. Populate local credentials through the configuration described above; never commit real secrets. The ignore rules exclude local secret files. Third-party frontend assets are retained where the pages depend on them and marked as vendored.

</details>
