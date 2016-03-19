This page describes the steps to create a new project.

## Announce your intention

As usual, if you have an idea, please share it in the dev-mail list and share it with other team members.

If nobody disagrees you can go on with the next point.

## Creating the repo

The first thing you need to do is to create a new repo or requesting a member of the team to do it on your behalf. Only Github managers can create new repos.

Follow these conventions:

| Type  | Format | Example |
| ------------- | ------------- | ------------- |
| Adapter  | [name]  | spring |
| cache  | [name]-cache  | hazelcast-cache |
| scripting  | [name]-scripting  | velocity-scripting |

## Project format

Projects should follow the typical maven structure.

Please add a site to the project. This site will be published to Github's gh-pages as documention. Example:
- Sources: https://github.com/mybatis/mybatis-3/tree/master/src/site
- Generated: http://www.mybatis.org/mybatis-3/

There is no need to create more than one languaje, so use your native languaje or the one you like more. As you may guess, english will probably have more readers.

## Legal Stuff

You need to add the following files to your repo. Get them from any other repo and just drop them in your repo's parent folder.

| File Name  | Description |
| ------------- | ------------- |
| LICENSE  | Project license (*)  |
| NOTICE  | Atribution notices (section 4 of the ASL)  |
| license.txt | Header license that will be added to all files by maven |
| .gitignore | Up to you |
| .gitatttributes | with text=auto so EOL are normalized |
| .travis.yaml | travis config file |
| travis folder | travis scripts to deploy snapshots |

(*) As stated in the contributions wiki page, code must follow the ASL 2.0 license.

## Travis integration

Once you have the repo, go to travis-ci and enable te CI for it.

The scripts inside the travis folder need your credentials to run. So you need to add your encrypted credentials to .travis.yaml file. For that use these commands:

```
travis encrypt CI_DEPLOY_USERNAME=[sonatype username] --add env.global
travis encrypt CI_DEPLOY_PASSWORD=[sonatype password] --add env.global
travis encrypt CI_SITE_PASSWORD=[github password] --add env.global
```

## Announcing

Project "portfolio" is listed here http://blog.mybatis.org/p/products.html

So go to Blogger, edit the products page and add your project to the list.
