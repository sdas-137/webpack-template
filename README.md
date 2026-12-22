# webpack-template
Template repository for projects using webpack

Installations: `npm install --save-dev webpack webpack-cli webpack-dev-server webpack-merge`

Build Project: `npm run build`

Run Dev Server: `npm run dev`

Deploy Project:
1. Run `git branch gh-pages` only the first time. Rest of the steps are to be run on every deploy or redeployment.
2. Ensure all work is commited. Run `git status` to check.
3. Run `git checkout gh-pages && git merge main --no-edit`.
4. Run `npx webpack`.
5. Run the following in order:
```bash
git add dist -f && git commit -m "Deployment commit"  
npm run deploy  
git checkout main
```
6. On GitHub, change **Source Branch** to `gh-pages`.

Links:
- [Dev Server](http://localhost:8080/)
- TOP articles for Webpack: 
  1. [Webpack](https://www.theodinproject.com/lessons/javascript-webpack)
  2. [Project: Restaurant Page](https://www.theodinproject.com/lessons/node-path-javascript-restaurant-page)
  3. [Revisiting Webpack](https://www.theodinproject.com/lessons/node-path-javascript-revisiting-webpack)
- [Webpack Modes Tutorial](https://webpack.js.org/guides/production/)
