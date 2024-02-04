This page describes the steps to create a new project.

## Announce your intention

As usual, if you have an idea, please share it with other team members in the dev mail list.

If nobody disagrees you can go on with the next point.

## Creating the repo

The first thing you need to do is to create a new repo or requesting a member of the team that has admin rights to do it on your behalf.

Follow these naming conventions:

| Type  | Format | Example |
| ------------- | ------------- | ------------- |
| DI Adapter  | [name]  | spring |
| Cache Adapter  | [name]-cache  | hazelcast-cache |
| Scripting Adapter  | [name]-scripting  | velocity-scripting |
| Any other | free | generator |

## Project format

Projects should follow the typical maven structure.

Please add a site to the project. This site will be published to Github's gh-pages as documentation during the release. Example:
- Sources: https://github.com/mybatis/mybatis-3/tree/master/src/site
- Generated: http://www.mybatis.org/mybatis-3/

There is no need to create more than one language, so use your native language or the one you like more. As you may guess, english will probably have more readers.

## Legal & Technical Stuff

You need to add the following files to your repo. Get them from any mybatis-parent repo and just drop them in your repo's parent folder.

| File Name  | Description |
| ------------- | ------------- |
| .github folder | Github Action workflows (may have some differences) |
| .mvn folder | Maven settings for building |
| .gitignore | Up to you |
| .gitatttributes | with text=auto so EOL are normalized |
| format.xml | Enables auto formatting on project |
| LICENSE  | Project license (*)  |
| LICENSE_HEADER | Header license that will be added to all files by maven |
| mvnw | maven wrapper *nix file |
| mvnw.cmd | maven wrapper windows file |
| NOTICE  | Atribution notices (section 4 of the ASL)  |
| renovate.json | renovate configuration for library updates |


(*) As stated in the contributions wiki page, code must follow the ASL 2.0 license.

## GHA Integration

Follow existing projects to make sure same keys setup for usage.  This may vary per project, use mybatis-parent as a guideline

## Listing the new product.

Project portfolio is listed here http://blog.mybatis.org/p/products.html

In that page end users can find:
- The project description
- The link to download it (in case the artifact is placed in Github's releases)
- The link to the docs.

So go to Blogger, edit the products page and add your project to the list.

Given you already are in Blogger you may want to add an entry announcing that you will start a new project. Maybe there are others interested in the project that may want to contribute!
