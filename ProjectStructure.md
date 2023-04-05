# Project Structure

.gitattributes:
- welche datein in lfs kommen etc


.gitignore: is klar


.lfsconfig: lfs configuration

.vsconfig: für visual studio
- TODO kann das weg?


curvedui:
- TODO brauchen wir das noch? rainer


SEE.cs:
- ... muss euch nicht interessieren
- rootfile für c#projekt


packages.config:
- TODO kann weg?


VsSEEExtension:
- bachelorprojekt: SEE soll dateien im Editor öffnen


ProjectSettings:
- irgendwelche asset dateien und die Projektversion


Packages:
- unit packagemanager settings
- manifest muss nicht angefasst werden, aber commited
- TODO systemsnumericsvector: kann das weg?


GitScripts:
- hattenwaschon


Data:
- Analysedaten
- große GXL-Datein sollte man mit xz komprimieren


Axivion:
- konfig-dateien für das Dashboard
- currently out of date -> falko
- muss man nix mit machen


Assets:
- ordner sind fast alle plugins
  - fast alles lfs pointer dateien

alles von uns in Assets:
- Editor: alles was mit Editor zu tun hat
- Models
- Native
- SEE: SEE selbst
- Plugins: TODO: alle plugins in unterordner "plugins"?
- Parser: codewindows quelltext anzeigen lassen (parser etc)
- Prefabs: TODO sollte eventuell in Resources/Prefacs?
- Resources: ... resourcen halt (audio, schriftarten etc..)
- SEETests: Edit-ModeTests für SEE (brauchen kein UnityUI) -> TODO vielleicht rename: SEEPlayModeTests
- SEEPlayModeTests
- Scenes:
  - TODO ArchitectureLibrary -> kann die weg?
- StreamingAssets: alles was auch in den Build rein soll
  - examples vllt in unterordner examples?

- Trailer: ... für den Trailer halt: Ansprechpartner: rainer koschke
