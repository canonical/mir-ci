# Preface

Use this guide when working on the GitHub test workflow.

IMPORTANT: Read the `.kb/agents.md` file.

# Concepts

## Workshop execution

The [test workflow](../test.yml) launches a workshop for each server/channel matrix entry.
It runs pytest under Xvfb with
`~/mir_ci` as the working directory, writes JUnit and coverage XML to the mounted project, and copies Robot logs from `~/pytest-temp` to the project
for artifact upload.
The workflow enables any selected PPA and installs the selected server snap channel before invoking the test action with pytest selectors and
reporting options.
Robot logs are collected separately after pytest.
