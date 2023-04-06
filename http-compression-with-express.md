## Wat is http compression ? 

HTTP-compressie is een techniek waarmee de grootte van de bestanden die worden overgedragen tussen een webserver en een webbrowser worden verkleind. Dit is vooral handig voor websites die veel statische bestanden zoals HTML, CSS en JavaScript bevatten, omdat deze bestanden vaak groot zijn en de laadtijd van een pagina kunnen vertragen.

```
const express = require('express');
const compression = require('compression');

const app = express();
app.use(compression());
```

## Onze applicatie 
Wij hebben deze code toe aan ons bestand zodat 