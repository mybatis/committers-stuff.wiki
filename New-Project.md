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

Once you have the repo, go to https://travis-ci.org/profile/mybatis and enable the travis-ci plugin for the repo.

The scripts inside the travis folder need your credentials to run. So you need to add your encrypted credentials to .travis.yaml file. For that use these commands:

```
travis encrypt CI_DEPLOY_USERNAME=[sonatype username] --add env.global
travis encrypt CI_DEPLOY_PASSWORD=[sonatype password] --add env.global
```

This will add a block like this to .travis.yaml file:

```
env:
  global:
    - secure: "jWLfOryabB89R5v7nD3V/8ke6+B26UW8E5wjwKj7dDhjfmGUg+KbOShqWrq4\nEAnyE4GltwDLxKErZ5aAPWcT47C3GJYocKtmTcec2sblqMdVVUd3udylrM1d\n66Yb0XZoqri9JJ9pb8ObDp5XRV+ZQ5xP0w1gboNY6SynJg/1FKk="
    - secure: "UV14rAITDqou5jObPInlIS3IYdf45LihGal9/+C4TLyhXLaVktbT/arFAAIF\ndpv9OM+YgeA7ZeRZLJ8vbgipO+rxizPNL1DqK1rp9s5B2F2y9+ir47nTwayL\n0RN7TgdswjzZZKOukWF2CVK1hjk+n8iFkCrorU22trmXlHc0aoE="
```

BTW, in case your .travis.yaml file has more than two entries, remove them and run the commands again. Otherwise you may have wrong previous values in your file.

Note that travis creates a new key pair for each repo and credentials are encrypted with the public part of that key. That means that you cannot copy the encrypted block from one repo to another. 

## Listing the new product.

Project portfolio is listed here http://blog.mybatis.org/p/products.html

In that page end users can find:
- The project description
- The link to download it (in case the artifact is placed in Github's releases)
- The link to the docs.

So go to Blogger, edit the products page and add your project to the list.

Given you already are in Blogger you may want to add an entry announcing that you will start a new project. Maybe there are others interested in the project that may want to contribute!
