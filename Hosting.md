
# Config

When you are asked during firebase init if you want to set as a single page app - and redirect everything to index.html, this is what gets added: 
```json
"rewrites": [{"source": "**", "destination": "/index.html"}]
```


