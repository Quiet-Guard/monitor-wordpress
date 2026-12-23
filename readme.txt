=== Quiet Guard ===
Contributors: laboiteacode
Tags: monitoring, errors, exceptions, error-tracking
Requires at least: 6.0
Tested up to: 6.8
Requires PHP: 8.2
Stable tag: 0.10.2
License: MIT
License URI: https://opensource.org/licenses/MIT

Report PHP errors, exceptions and fatal shutdowns from WordPress to a Quiet Guard server.

== Description ==

Quiet Guard centralises errors from your sites. This plugin captures
uncaught PHP exceptions, fatal shutdowns and userland fatal errors, and forwards
them to your Quiet Guard server over HTTPS, using the per-project API key.

Notices and warnings are not forwarded. Each one used to cost a blocking HTTP
request while the page was rendering, which a visitor reads as a slow site and
which fills a monthly event allowance in a day. This version has no setting to
turn that reach back on.

Built on the framework-agnostic core `quiet-guard/monitor-php`, the same engine
that powers the Laravel and Symfony clients.

== Installation ==

1. Build the plugin with its dependencies: `composer install` inside the plugin
   directory (vendors the monitor core), then zip the folder.
2. Upload it under wp-content/plugins/ and activate it.
3. Go to Settings → Quiet Guard and fill in the server URL and project key.

An unbuilt folder (without its `vendor/` directory) activates safely: the plugin
captures nothing and shows an admin notice asking for the missing build step.

== Notes ==

* Capture is additive: WordPress' own error handling still runs, and an
  uncaught exception still ends on WordPress's error page and its recovery mode.
* A `php-error.php` drop-in replaces WordPress's error page and the hook the
  plugin reads fatals from: under such a drop-in a fatal is reported only if
  the drop-in raises no error and does not `exit`.
* Application log forwarding is not part of this plugin yet; it captures errors,
  exceptions and fatal shutdowns only.
* The admin screen strings are currently English only. The plugin declares the
  `laravel-monitor` text domain; full translation support is planned.
* Encrypted storage of the captured content is enforced server-side per team.
* Dependency/vulnerability scanning for WordPress core, plugins and themes is on
  the roadmap (a WordPress-specific advisory source on the server, distinct from
  the Packagist source used for Composer-based apps).

== Changelog ==

= 0.10.2 =

* Changed: the bundled core is required as `^0.10.2`. No change of its own otherwise: released with the family.

= 0.10.1 =

* Changed: the bundled core is required as `^0.10.1`. No change of its own otherwise: released with the family.

= 0.10.0 =

* Changed: the bundled core is required as `^0.10.0`. No change of its own otherwise: released with the family.

= 0.9.0 =

* Changed: the bundled core is required as `^0.9.0`. No change of its own otherwise: released with the family.

= 0.8.1 =

* Changed: the bundled core is required as `^0.8.1`.

* Fixed: an uncaught exception left the visitor a blank page answered HTTP 200,
  with no WordPress error page and no recovery mode email, because the plugin's
  handler ended the request itself. Once reported, the exception is now handed
  back to PHP, which logs it, answers 500 and lets WordPress handle it as it
  would without the plugin.
* Fixed: a fatal error (memory exhausted, maximum execution time, a compile
  error) was read only from `error_get_last()` after WordPress's own fatal
  handler had run, and anything that handler raised first, even a suppressed
  warning, replaced it: the report was lost. The plugin now reads it from
  WordPress's `wp_php_error_args` filter, keeps the shutdown hook as a
  fallback, and reports a crash that reaches both once.

= 0.8.0 =

* Changed: the bundled core is required as `^0.8.0`. No change of its own: released with the family. The bundled core now masks presigned storage addresses.

= 0.7.1 =

* Changed: the bundled core is required as `^0.7.1`. No change of its own: released with the family. The plugin forwards no logs, so the core's log-context fix does not concern it.

= 0.7.0 =

* Changed: the bundled core is required as `^0.7.0`. No change of its own: released with the family.

= 0.6.0 =

* Security: credentials are masked by their shape wherever they sit, through
  the bundled core (Stripe keys, an AWS access key id and its secret key when
  it follows one, GitHub, GitLab and Slack tokens, JWTs, private key blocks, a
  Quiet Guard project key, the password of a `user:password@host` in an
  address); a code snippet line that hands a literal to `new PDO(...)`,
  `mysqli_connect(...)` or another call whose arguments are credentials is
  masked whole; a field the engine could not read is withheld as
  `[redacted:unscannable]` rather than sent as it came.
* Security: a percent-encoded value (an email written `%40`, a number written
  with `%20`) is read decoded by the bundled core, so a URL quoted in an error
  message is masked as it would be in clear.
* Changed: the bundled core is required as `^0.6.0`.

= 0.5.0 =

* Changed: the bundled core is required as `^0.5.0`. Nothing else changes in
  the plugin: this release follows the Laravel SDK's `--exclude-table` backup
  option, and the core carries no change of its own.

= 0.4.0 =

* Changed: the bundled core is required as `^0.4.0`. Nothing else changes in
  the plugin: this release follows the Laravel SDK's automatic heartbeats, and
  the core carries no change of its own.

= 0.3.1 =

* Added: `signature` joins the masked names, as in the other clients. A value
  under that name, or a source line that gives it a value, is masked.
* Fixed: a name written with hyphens is masked like its underscore spelling
  (`api_key` masks `x-api-key`), and a source line tries a masked name in its
  other spelling when a hyphen or an underscore sits inside it. `db_`, which
  ends with one, keeps its own, so a line such as `'db-new'` stays readable.
* Fixed: a source line that gives a value to an array index named in quotes,
  such as `$config['password'] = '...'`, is masked whole, and so is a
  comparison with one. The `']` between the name and the `=` let such lines
  travel in clear.
* Fixed: a source line that calls a static method, such as `Auth::check()`, is
  no longer masked whole. The first colon of `::` was read as the start of a
  value, so such lines were hidden, the line of the error included.
* Changed: the bundled core is required as `^0.3.1`.

= 0.3.0 =

* Added: stack traces start at the **throw site**. The exception's own file and
  line travel as frame zero, since PHP's trace starts at the caller and never
  held the failing line. `trace_limit` counts that frame.
* Added: application frames carry a **source snippet**, the five lines on each
  side of the frame's line, so the dashboard shows the failing line in context.
  WordPress core, `wp-config.php` and the dependencies never carry one, and a
  line that names a secret and gives it a value is masked whole. The
  `code_snippets` option key (default on) switches it off.
* Changed: the bundled core is required as `^0.3.0`.

= 0.2.2 =

* Fixed: the server URL is optional. The bundled core resolves an empty address
  to the hosted service, so a site only has to paste its project key.

= 0.2.1 =
* Fixed: a wrong key, a wrong server address or a refused report now writes a
  `[Quiet Guard]` line to the PHP error log, which is `wp-content/debug.log`
  where `WP_DEBUG_LOG` is on. Until now every one of those failed in complete
  silence, with nothing to see anywhere.
* Changed: only uncaught exceptions, fatal shutdowns and userland fatal errors
  are reported. Notices and warnings are not, and there is no setting to restore
  them. Each one was a blocking HTTP request during page rendering, so one
  warning inside a loop over five hundred rows was five hundred requests in a
  single page load.
* Changed: the same error on the same line is reported once, and a request stops
  at twenty reports.
* Fixed: an exception message, class name or file path too long for the server
  now arrives trimmed instead of being refused and lost.
* Fixed: French social security numbers from Corsica are masked before sending.
  The check digit was computed in a way that could never succeed for them, so
  they travelled in clear.
* Fixed: a server address that already ends in `/api/v1` is accepted, and
  surrounding whitespace is ignored.
* Changed: requires PSR-3 version 2 or 3. The bundled logger is typed and cannot
  run against version 1.

= 0.2.0 =
* Changed: the Composer package and the PHP namespaces moved to Quiet Guard.
  Update the package name in your `composer.json` and any `QuietGuard\` imports;
  the wp-admin screen, the stored options and the plugin slug are unchanged.

= 0.1.0 =
* Initial release: global exception, error and fatal-shutdown capture forwarded
  to a Quiet Guard server, with a wp-admin settings screen (server URL,
  project key, release, enable switch) and key-based context scrubbing.
