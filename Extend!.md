## Extendability

You can modify, bypass and add a new functionality of your own. Sky is the limit here.

### Domain

You can modify the domain to be hosted on your github, or your own web server. To do this you need
to deploy the clone of this [repository](https://github.com/diareuse/gecko-fe) and set
the [domain](gecko-core/src/main/java/gecko/builder/GeckoConfiguration.kt) variable to your own.

### Serialize

Create your own data format by implementing
the [`MetadataAdapter`](gecko-core/src/main/java/gecko/MetadataAdapter.kt) and providing in the
configuration.

> Beware! The integration with Gecko Frontend (and by extension the link builders) will not work
> when using a proprietary format!

### Compress

Compression is by default executed in a GZIP format. You can implement your own compression
mechanisms by implementing [`Gecko`](gecko-core/src/main/java/gecko/Gecko.kt). Please visit
the [builder](gecko-core/src/main/java/gecko/builder/GeckoBuilder.kt) to understand how to chain
Gecko together.

> Beware! The integration with Gecko Frontend (and by extension the link builders) will not work
> when using a proprietary compression method!

### Encode

The encoding used for passing data to the frontend is Base64 by choice. You can however swap the
encoding for something of your own.

> Beware! The integration with Gecko Frontend (and by extension the link builders) will not work
> when using a proprietary compression method!

### and more!

As mentioned before all you really need is the knowledge of chaining Gecko together and with it you
can do almost anything. Browse the current code for ideas, suggest new integrations and steps in the
issues!

Resources:

- [`Gecko`](gecko-core/src/main/java/gecko/Gecko.kt)
- [`GeckoBuilder`](gecko-core/src/main/java/gecko/builder/GeckoBuilder.kt)