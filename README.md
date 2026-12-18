# Spicetify-Dist-Finder
Dist Finder is a music distribution research tool designed to help users identify the distributors and labels behind music releases on Spotify.

It provides a convenient way to explore music distribution information, analyze releases, and discover which companies are responsible for delivering music to streaming platforms.

Features

Identify music distributors behind Spotify releases.

Explore label and release information.

Research distribution companies and their catalogs.

Simplify music industry research.

Access distribution information directly through Spotify using the Spicetify extension.

Spicetify Extension Installation

You can install the Dist Finder extension directly into your Spotify client using Spicetify.

Requirements

Spotify Desktop

Spicetify CLI

Dist Finder Extension

Installation

1. Install Spicetify

Open PowerShell and run:

iwr -useb https://raw.githubusercontent.com/spicetify/cli/main/install.ps1 | iex

2. Download Dist Finder

Download the Dist Finder extension .js file from this repository.

3. Move the Extension

Copy the downloaded JavaScript file into the following directory:

%appdata%\spicetify\Extensions

If the Extensions folder doesn't exist, create it manually.

4. Enable the Extension

Open PowerShell and run:

spicetify config extensions dist-finder.js
spicetify apply

Replace dist-finder.js with the actual filename if it is different.

5. Restart Spotify

Restart Spotify Desktop. The Dist Finder extension should now be installed and ready to use.

Troubleshooting

If the extension does not appear:

Make sure Spicetify is installed correctly.

Check that the extension is in the correct directory.

Verify that the filename matches the configuration.

Run spicetify apply again.

Check whether the extension supports your current Spotify version.

Disclaimer

Dist Finder is an independent music research tool and is not affiliated with Spotify or any music distribution company.

Developed for music industry research and distribution discovery.
