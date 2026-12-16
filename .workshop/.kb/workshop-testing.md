# Preface

Use this guide when working inside the Workshop container.
See [README.md](../../README.md) for launching it from the host.

IMPORTANT: Read the `.kb/agents.md` file.

# Concepts

## Container layout

The [Workshop definition](../mir-ci.yaml) uses an Ubuntu 26.04 container.
The repository is mounted at `/project`; the setup binds `/project/mir-ci/mir_ci` to `~/mir_ci` so confined YARF can access the suite.
Both paths refer to the same source.
The [setup hooks](../mir-ci/hooks) install system dependencies, create `~/mir-ci-venv`, and install the project editable.

The environment uses Python 3.12 because some test dependencies do not support Python 3.14.
Login shells activate `~/mir-ci-venv`; for tools launched without a login shell, run `export UV_PROJECT_ENVIRONMENT="$HOME/mir-ci-venv"` and activate
it explicitly with `source ~/mir-ci-venv/bin/activate`, or invoke its executables by absolute path.
The setup also configures `MIR_CI_VARIANT=noble` and unsets `WAYLAND_DISPLAY` in `~/.profile`; non-login shells may need these settings explicitly.

## Actions without `workshop run`

The [Workshop definition](../mir-ci.yaml) contains the commands for each action.
Run the relevant commands inside the container, substituting pytest selectors and options for `"$@"`;
do not run the action's `exit` command in an interactive shell.
The `see` action requires the desktop interface and `DISPLAY`.

The `--deps` commands can install packages and snaps; run them only when needed.
Pytest clears the supplied `--basetemp` directory, so choose a different directory if existing results must be preserved.
The actions generate an `index.html` in `~/pytest-temp`; a container service serves that directory on port 8001.

For focused tests with dependencies already installed, use `pytest` from `~/mir_ci` directly.
See [pytest.ini](../../mir-ci/mir_ci/pytest.ini) for markers and fixture configuration.

## Diagnosing confined compositor failures

Use `WAYLAND_DEBUG=1` on a targeted pytest invocation to inspect protocol requests and events.
When a snap-confined compositor runs inside an unprivileged LXD container, AppArmor denial records may only be visible in the host kernel log.
Correlate the snap profile, operation, and file with the failure before changing client code or confinement.
