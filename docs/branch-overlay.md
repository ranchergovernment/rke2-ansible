# Development branch overlay

The development branch keeps its additional role tasks in
`roles/rke2/tasks/overlay_*.yml` and its additional handler in
`roles/rke2/handlers/overlay_fapolicyd.yml`. The existing role files import
these at the points where their ordering, conditions, and tags are needed:

- `tasks/pre_reqs.yml`: cgroup v2, NVIDIA prerequisites, and fapolicyd rules.
- `tasks/main.yml`: NVIDIA manifest deployment, plus the prerequisite handler
  flush and NVIDIA validation.
- `tasks/rpm_install.yml` and `tasks/tarball_install.yml`: RPM signing key,
  tarball version detection, and fapolicyd trust.
- `handlers/main.yml`: fapolicyd trust handler.

Not every branch change can be an additive task import. Role defaults remain in
`defaults/main.yml` so Ansible loads them with normal role-default precedence.
The fapolicyd restart condition and generated-token API host fallback modify
existing behavior in place. The fapolicyd rules import replaces the upstream
rules task rather than running both. The artifact downloader and NVIDIA
validation and manifest are already separate files; `.gitignore` and the
project README also contain branch changes.

When updating from upstream, compare these integration points and the files they
replace against the new upstream versions. Preserve the import ordering and
conditions; merely copying overlay files into a new checkout is not sufficient.
