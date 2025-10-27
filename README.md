local_eventstack (Moodle local plugin)

This is a barebones Moodle local plugin scaffold intended for local development within this repository. It can be mounted into the Moodle app using the provided DDEV helper command.

Installation / mounting
- Ensure the Moodle app in apps/moodle is set up and running under DDEV.
- From the repository root, mount this plugin into the running Moodle instance:
  ddev -s moodle install-moodle-plugin ../packages/moodle-plugins/eventstack
- After restart, the plugin will be available inside the container at /var/www/html/local/eventstack and visible in your Moodle site under Site administration -> Plugins -> Local plugins.

Requirements
- Moodle 4.5+ (matches the apps/moodle version in this repo)

Included files (minimum required)
- version.php: Plugin metadata and requirements
- lang/en/local_eventstack.php: Language strings (including pluginname)

Notes for deriving your own plugin from this template
- Duplicate this folder and rename it to your plugin name.
- Update all occurrences of:
  - Folder name: eventstack -> yourplugin
  - Component name: local_eventstack -> local_yourplugin (in version.php and lang files)
  - Language strings in lang/en/*

About READMEs
- Yes, a plugin-specific README belongs in the plugin folder (this file) so it travels with the plugin.
- The workspace-level README at packages/moodle-plugins/ documents the overall plugin development workspace.