1. [Local] Create new branch
2. [Local] Bump version of `package.json`
    ```sh
    # bump major version
    npm version major
    # bump minor version
    npm version minor
    # bump patch version
    npm version patch
    ```
3. [Local] Bump version of `src/app.ts`
4. [Local] Push branch to remote
5. [GitHub] Create PR into default branch
6. [GitHub] Merge PR
7. [Local] Pull from remote
8. [Local] Publish to npm
    ```sh
    npm publish
    ```
