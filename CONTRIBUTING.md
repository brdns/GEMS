# Contributing to GEMS

GEMS welcomes contributions in all forms: code, documentation, model libraries and examples.

The [developer guidelines](https://gems-energy.readthedocs.io/en/latest/support/dev-guidelines/) define the rules shared by the GEMS repositories: issues, branch names, pull request titles, labels, merge strategy and releases. This page is a summary. The guidelines prevail.

## Where to Contribute

| Contribution | Repository |
|---|---|
| Documentation, model libraries and examples | [GEMS](https://github.com/AntaresSimulatorTeam/GEMS) |
| Code of the Python interpreter | [GemsPy](https://github.com/AntaresSimulatorTeam/GemsPy) |
| Code of the PyPSA converter | [PyPSA-to-GEMS-Converter](https://github.com/AntaresSimulatorTeam/PyPSA-to-GEMS-Converter) |
| Code of the Antares legacy converter | [AntaresLegacyModels-to-GEMS-Converter](https://github.com/AntaresSimulatorTeam/AntaresLegacyModels-to-GEMS-Converter) |

The code of the interpreter and of the converters is not in the GEMS repository. To contribute code, fork the repository that holds it.

To contribute to Antares Simulator, follow [its contributing guide](https://github.com/AntaresSimulatorTeam/Antares_Simulator/blob/develop/CONTRIBUTING.md).

## Steps

1. **Open an issue** in the repository you want to change. A pull request without an issue is only accepted for a trivial documentation fix or an emergency hotfix.
2. **Fork the repository** and clone your fork: `git clone https://github.com/YOUR_USERNAME/REPOSITORY.git`
3. **Create a branch** from `main`, named after the type of change: `git checkout -b docs/your-change` for documentation, `git checkout -b feature/your-change` for a new feature.
4. **Make your changes.** See the sections below.
5. **Commit your changes** with a clear message and a sign-off. See [Developer Certificate of Origin](#developer-certificate-of-origin).
6. **Push to your fork**: `git push origin docs/your-change`
7. **Open a pull request** that targets `main` and links the issue. Labels and title follow the developer guidelines.

### Code

- Follow the existing code style and conventions.
- Write tests that cover your change.

### Documentation

- Use Markdown and follow the existing structure.
- Build the documentation locally if you can.

### Libraries and Examples

- Put a new library as a `.yml` file in the `libraries` folder.
- Test the library with at least one example study, and add this study to the `resources` folder.

## Developer Certificate of Origin

Every commit must be signed off. The `Signed-off-by` line gives the name and email of the commit author. It states that you agree to the [Developer Certificate of Origin](https://developercertificate.org/).

Sign off a commit with `-s`:

```bash
git commit -s
```

To sign off the commits already on your branch, rebase it, then push it again with `git push --force-with-lease`:

```bash
git rebase --signoff origin/main
```

## Security

Do not report a security vulnerability in a public issue. Follow the [security policy](https://github.com/AntaresSimulatorTeam/GEMS/security/policy), in the `SECURITY.md` file at the root of the GEMS repository.

## Code of Conduct

Everyone who takes part in the project follows the code of conduct, in the `CODE_OF_CONDUCT.md` file at the root of the GEMS repository.
