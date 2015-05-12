# Installation Instructions

1. Download the Squeak image provided by the chair (currently [here](https://www.hpi.uni-potsdam.de/intern/studium/materialien/aktuell.html?tx_simplefilebrowser_pi1%5Bpath%5D=%2Fexport%2Fwww4%2FFG_SoftwareArchitekturen%2FSoftwareEngineering1_V%2FImage&tx_simplefilebrowser_pi1%5Bfile%5D=8991dab14bf2824c175011a14de4ae22))

2. Clone the repository

3. Import the repository in Squeak:
Monticello-Browser -> + Repository -> filetree -> Choose the packages directory of the cloned repo -> open -> load

4. Load all packages except the Webclient package (Squeaks native client is better)

5. Move the fonts folder out of the repository to Resources/Scamper/ of your Squeak image.

6. In Squeak search for installFonts. The CSSFontFormatter should pop up. Insert "self installFonts" as comment and execute it. Squeak should now import the new fonts.

7. Execute "Scamper openInUrl: 'http://www.google.com'." in your Workspace. Scamper should pop up showing Google.