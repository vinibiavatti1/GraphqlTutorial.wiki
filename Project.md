The first thing we will do is to create our project. For this, we will use the NodeJS Package Manager (NPM) to create the project structure, and install the dependencies:

```bash
$ npm init -y
```

The dependencies we will use are:
- express (To build the Rest API)
- express-graphql (To link GraphQL to express)
- graphql (The graphQL library properly)

To install these dependencies you can use the following command:

```bash
$ npm install express express-graphql graphql --save
```

Almost done. We will create our entrypoint file called by `index.js` inside the `src` folder following the default way for project structures. The project structure will be:

```text
\- node_modules
   \- ...
\- src
   \- index.js
\- package.json
```

Very well. Let's go to the next step that will introduce the basic of GraphQL schemas.
- Next: [[Schema]]
- Previous: [[Home]]