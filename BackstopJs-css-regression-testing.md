`npm install --save-dev backstopjs`

Generate config `cd node_modules/backstopjs/ && npm run genConfig && cd -`

Now scenarios in `backstop.json`

Selectors list is a list of screenshots of actual selectors

Generate screenshots `cd node_modules/backstopjs/ && npm run reference && cd -`

Run first test `cd node_modules/backstopjs/ && npm run test && cd -`

Now we can make changes in css and can run npm run test again!

