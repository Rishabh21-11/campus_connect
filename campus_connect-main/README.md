clone it 

get a connection url from neon postgree and add it into .env file

also add a jwt secret in .env using:
Generate a long random secret:
```
node -e &quot;console.log(require(&#39;crypto&#39;).randomBytes(32).toString(&#39;hex&#39;))&quot;
```
Copy the output. Open your .env file and add a new line with it (no spaces, no quotes):

JWT_SECRET=paste_the_long_random_text_here




also after all thiss
before running npm run dev in api folder 

run 
```
npm run db:setup
npm run db:seed
```