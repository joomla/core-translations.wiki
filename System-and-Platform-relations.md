The below information explains the relations between the various entry points (systems), connected to the central hub.
The GitHub Core-Translations repository, where this wiki is located. (Is the Central Hub)

## Joomla GitHub Repositories
* Core Translations as the bucket between the Core CMS GitHub, the Crowdin system, Repositories of proofreaders.
* Language Pack - https://github.com/joomla-extensions/pkg_languagepack
* Download Site - https://github.com/joomla/downloads.joomla.org

## Crowdin Project
The https://joomla.crowdin.com/ project holds every part of the translation structure including our extensions, websites, marketing stuf.

## Download Website
The language distribution within the site depends on the following parts.
* AWS S3 to store the files, in the specific version translation folder.
* ARS a component within the site which holds the distribution categories en the releases created by the proofreaders.
* Languagepack component (https://github.com/joomla-extensions/pkg_languagepack) a frontend solution used by the proofreaders to upload new versions.