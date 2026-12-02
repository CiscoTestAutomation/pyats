November 2026
=============

November 24 - Pyats v26.11
--------------------------



.. csv-table:: New Module Versions
    :header: "Modules", "Version"

    ``pyats``, v26.11
    ``pyats.aereport``, v26.11
    ``pyats.aetest``, v26.11
    ``pyats.async``, v26.11
    ``pyats.cisco``, v26.11
    ``pyats.connections``, v26.11
    ``pyats.datastructures``, v26.11
    ``pyats.easypy``, v26.11
    ``pyats.kleenex``, v26.11
    ``pyats.log``, v26.11
    ``pyats.reporter``, v26.11
    ``pyats.results``, v26.11
    ``pyats.robot``, v26.11
    ``pyats.tcl``, v26.11
    ``pyats.topology``, v26.11
    ``pyats.utils``, v26.11




Changelogs
^^^^^^^^^^

--------------------------------------------------------------------------------
                                      New                                       
--------------------------------------------------------------------------------

* kleenex
    * Added an optional final-failure callback to KleenexEngine and from_cleandefs. It runs once in the parent after worker and recovery retry cleanup, including the Easypy invocation-deadline path.
    * Added optional MCP inspection for Easypy job/task Clean and standalone Kleenex with the current testbed, device attempts, and log references. Standalone accepts mcp_on_fail and mcp_timeout programmatically and equivalent CLI options registered by an installed MCP package.
    * Continue, inspection timeout, and MCP errors preserve the original Clean failure and normal teardown. Bringup failures are excluded.

* topology
    * Added optional device management physical_interface for the cabled management port.

* easypy
    * Modified ``get_backend_name`` and ``get_suite_id``
        * Recognize ``FIREX_TEST_NAME`` as the ``firex`` backend and use its value as the suite identifier.

* aetest
    * Support nested ``@aetest.loop`` and ``@aetest.retry`` decorators on testcases, test sections, and subsections. Decorator order determines retry scope; inner loop parameters override outer values. Nested default UIDs share one section-name prefix. Calling ``aetest.loop.mark()`` again replaces the previous runtime loop on that target without removing its loop or retry decorators.
    * Retry selectors can target looped sections, with qualified selectors taking precedence over bare names. Reports retain each attempt and roll up only the attempts that contribute to the final result.

--------------------------------------------------------------------------------
                                      Fix                                       
--------------------------------------------------------------------------------

* cisco
    * Modified BusinessTelemetryPlugin
        * Use local containers when the easypy multiprocessing manager is unavailable, allowing CLI help to load the plugin successfully.

* connections
    * Modified ConnectionManager
        * Preserve connection class and pool settings omitted from reconnect requests using the same connection path.

* reporter
    * Modified ReportServer
        * Removed reporter.sock from runinfo at shutdown. Missing sockets do not affect shutdown or run results.

* log
    * Modified log viewer and live view application setup
        * Use a shared aiohttp application instead of subclassing web.Application to avoid inheritance deprecation warnings.
    * Modified command imports
        * Defer log-server and archive support until the log command needs it.
    * Modified install_requires
        * Removed the direct chardet requirement from logging.
    * Updated python-socketio and python-engineio requirements
        * Allow the python-socketio release patched for CVE-2026-48804.
    * Updated the bundled LiveView client
        * Use a Socket.IO client compatible with the upgraded server.

* pyats
    * Modified CLI startup
        * Defer command implementations, including Cisco commands, and unrelated shell/IPython, topology, log-server/archive, configuration, and YAML imports until needed. This avoids loading runtime components unrelated to the selected command while preserving normal command execution, registration, help, plugin flags, and inheritance behavior.
    * Modified manifest execution
        * Import runtime dependencies only for the selected execution path.
    * Modified version command loading
        * Keep generic check/update defaults lazy and idempotent, and preserve installer-specific Cisco check/update commands so internal installs continue using Cisco package mappings.
    * Modified EXTRA_TEMPLATE
        * Added BinaryOrNot>=0.4.4,<0.5.0 for Cookiecutter binary file handling.
        * Set the chardet upper bound to <7.0.0 because BinaryOrNot 0.4.4 does not support chardet 7.x.
    * Modified YAML reference markup
        * Return ``None`` or an empty string for missing paths when requested with ``null_on_fail=True`` or ``empty_on_fail=True``.

* ats.cisco
    * Modified environment and testbed command loading
        * Load built-in commands lazily while preserving subclass-defined and explicitly empty subcommand lists, so extending these commands does not silently discard custom behavior.
    * ``testbed bringup -v`` now enables debug logging in the bringup worker.
    * Modified testbed export
        * Use the asynchronous LAASv2 client when exporting a reservation.

* kleenex
    * Modified public exports
        * Resolve exports lazily to avoid importing unrelated runtime components when importing the package.
    * Resolve device-scoped ``%{self...}`` references after the clean template is merged with device data.
    * Improved bringup startup diagnostics so failures include the worker phase, process status, captured stderr, and Python stack traces for startup hangs.

* easypy
    * Removed the unused ``LogViewerServer`` import from the logging plugin to avoid loading the web server during job help.
    * Apply testcase rerun selection by task ID when the testscript checkout path changes between runs.
    * Modified EasypyRuntime
        * Avoided starting the synchro process when rendering CLI help.
    * Report task harness setup exceptions as errored tasks and associate the job log with the task report entry. Close the reporter context when finalizing a task that was already registered.

* utils
    * Modified install_requires
        * Added Requests>=2.26.0 with chardet support for URL-loaded YAML.
        * Set the chardet upper bound to <7.0.0 because 7.x changes legacy HTTP response decoding.
        * Allows chardet 5.x and 6.x when supported by the installed Requests version.
    * Modified pyATS_HelpFormatter
        * Restored help text rendering with Python 3.14 argparse.
        * Fixed usage wrapping when argparse emits colored help fragments.

* installer
    * Modified package version matching
        * Match requested release components so versions such as ``26.1`` do not select ``26.10``. Log invalid package versions returned by the package index.
        * Include ``uniclean`` in version-matched installs for targets earlier than ``26.6``, which depend on it through ``dyntopo.laas``.
