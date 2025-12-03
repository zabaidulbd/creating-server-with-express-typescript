1. for initialization and creating package json file: npm init -y
2. for install express…… npm install express --save    
3. remove from pacakage json ‘**type**’ because when we use **ts config** we found type there..
4. then istall typescript… npm i -D typescript
5. then initialize type script….. npx tsc —init
6. then configure tsconfig file. comment uncomment for necessity.
7. for runing typescript directley in node js:     npm i -D tsx 
8. when we want to current change type tsx -w… for watch real time
we write package.json 's script a dev option……
”dev”: “npx tsx watch ./src/server.ts”
9. for running server type: npm run dev.
10. we create express server with typescript and check is it track real time or not.
