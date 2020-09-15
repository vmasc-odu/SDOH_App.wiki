# VMASC Teams Software Guidelines and Practices #

This document is a living document. It will contain some basic information to general VMASC practices and specifically will have points about certain software we are using. In most cases this document serves as suggested practices. Each project and each team will come up with their own processes to manage such things, this document serves to help introduce some common practices.

## Installing Software ##

Depending upon your role within the team and the specific computers you are using there might be limitations on software installation practices. In general if you have specific software that needs installing please send an email to <vmaschelp@example.com> explaining what software you need.

For other information related to software we do have access to please see some of the [documentation provided by ODU](https://www.odu.edu/ts/software-services).

If there is a specific software that isn't included please talk to your team leads before requesting access via VMASC Help - as these additional cost items have to be budgeted and allocated before they can be processed through VMASC Help and in most cases can take a few days to purchase/install.

## Inner Source Methodology ##

* GitHub Resource on Inner Source Concepts
    [GitHub Inner Source](https://resources.github.com/whitepapers/introduction-to-innersource/)

## Version Control Practices ##

If you are unfamiliar with Version Control please see the following documentation

* [GIT, What is GIT?](https://git-scm.com/video/what-is-git)
* [GIT, What is Version Control?](https://git-scm.com/video/what-is-version-control)]
* [Documentation on Version Control](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)

### Trunk Method ###

* Great Visual Resource
    This is a simplified trunk approach and we are going to start here
        [Successful Git Branching Model](https://nvie.com/posts/a-successful-git-branching-model/)
* More detailed information found here
    [Trunk Based Development](https://trunkbaseddevelopment.com/)

#### Smart Commits ####

* For Jira Integration to sync across services
    [Jira Smart Commits](https://vmasc.atlassian.net/plugins/servlet/ac/com.github.integration.production/github-post-install-page)
* For Microsoft Azure Devops to Sync across services
    [Azure DevOps Link Commits](https://docs.microsoft.com/en-us/azure/devops/boards/github/link-to-from-github?view=azure-devops)

## Markdown Format ##

* Suggest this VS Code Extension and Markdown Standard
    [MarkdownLint](https://github.com/DavidAnson/markdownlint)

## Source Code Editor(s) & Integrated Development Environment(s) ##

### VS Code ###

#### Plug-ins ####

These are just a list of some recommended plug-ins based on experience - in no particular order.

* [C# XML Documentation Comments](https://marketplace.visualstudio.com/items?itemName=k--kato.docomment)
    For those users familiar with Visual Studio and the /// this plug-in adds that capability within VSCode as well as some other XML based documentation capabilities
* [MarkdownLint](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint)
    Good markdown documentation/standard and will automatically flags your markdown format for best practices
* [Bracket Pair Colorizer](https://marketplace.visualstudio.com/items?itemName=CoenraadS.bracket-pair-colorizer)
    Provides a level of coloring for your brackets
* [Alphabetical Sorter](https://marketplace.visualstudio.com/items?itemName=ue.alphabetical-sorter)
    A highlighted selection with Ctrl+Shift+A will sort the entire selection alphabetically
* [Python in VSCode](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
* [PowerShell in VSCode](https://marketplace.visualstudio.com/items?itemName=ms-vscode.PowerShell)
* [Convert Markdown to PDF](https://marketplace.visualstudio.com/items?itemName=yzane.markdown-pdf)
* [Draw IO Integration in VSCode](https://marketplace.visualstudio.com/items?itemName=hediet.vscode-drawio)
* [Docker in VSCode](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker)

### Visual Studio ###

For Unity based projects we generally use a combination of [VSCode](https://code.visualstudio.com/download) and [Visual Studio Community](https://visualstudio.microsoft.com/downloads/).

## GitHub ##

### Member Privileges ###

* Base Permissions
    Read
* Repository Creation
    Public
        Never create a public repository unless specifically tasked to
    Private
        All organizational repositories will be private and remain private.
* Repository Forking
    False = Allow forking of private repositories
* Actions
    True = Enable local Actions only for this organization
* Member Team Permissions
    False = Allow members to create teams

## Agile Communication Tools ##

### Atlassian Confluence ###

[Atlassian Confluence](https://vmasc.atlassian.net/wiki/home) is our current software we use for writing up end of day reports and meeting notes. Please spend the time creating your personal profile page and see [John Shull](JShull@odu.edu) for aditional information.

### Microsoft Teams ###

Microsoft Teams is our current place to hold most of our internal conversations for the various projects we are working towards. Feel free to use this service for whatever purposes your team and project are required to. For best practices with how we use Teams see the below information.

* Internal and External Microsoft Teams
    Currently at VMASC we are using Microsoft Teams to provide a way for centralized communication between various individuals on various projects.
    These conversations are broken out initially by a root *Team* which for the most part is project specific
    Within the root Team there are various channels to meet the projects and members needs.
        Internal Channel
            Generally within the root team setup there will be a private channel called *Internal team* - this channel within the project root team is to only contain VMASC personnel
        External Channel
            Equally as with the internal team channel we also generally have an external team channel - this channel usually serves to provide an open communication effort with outside stakeholders/customers etc. this channel can vary across projects as in a lot of cases we have internal projects that do not have any immediate external stakeholders.
* Best Practices for Microsoft Teams and Files
    Currently files are saved and stored by channel - these files are considered support material - any vitally important files/data should be maintained within a centralized system that enables proper version control policies - like GitHub.

## Cloud Compute Services ##

We have an organizational account setup for *AWS services*. If these services are needed for various prototyping and configuration please see one of the team leads and they will work with the organizational IT on configuring those services for you.

### Additional Links/Resources ###

* [Download GitHub Desktop](https://desktop.github.com/)
* [Download MS Teams](https://teams.microsoft.com/downloads)
