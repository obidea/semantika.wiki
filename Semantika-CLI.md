The Semantika Command Line Interface (CLI) is a unified tool that allows users to interact directly to Semantika application interface. The tool is available at [GitHub download page](https://github.com/obidea/semantika-cli/releases).
```
usage: semantika queryanswer [OPTIONS...]
           (to execute query answer)
       semantika rdb2rdf [OPTIONS...]
           (to execute RDB2RDF export)
where OPTIONS include:
 -c,--config <path>     path to Semantika configuration file (default=./application.cfg.xml)
 -f,--format <format>   flush result in selected format (options: N3,TTL,XML,JSON)
 -help                  print this message
 -l,--limit <size>      limit the number of returned query result
 -o,--output <path>     path to output file to flush the result
 -q,--quiet             be extra quiet
 -sparql <arg>          input SPARQL query
 -sql                   show the generated SQL (for 'queryanswer' only)
 -v,--verbose           be extra verbose
 -version               print the version information and exit

Example:
  ./semantika queryanswer -c application.cfg.xml -l 100 -sparql 'SELECT ?x WHERE { ?x a :Person }'
  ./semantika rdb2rdf -c application.cfg.xml -o output.n3 -f N3
```

Change Log
----------
**v1.3: July 8, 2014**

* The option `--config` has a shortcut `-c`.
* The option `--output` has a shortcut `-o`.
* The option ~~`--query <path>`~~ is no longer supported. Use `-sparql` to write the query immediately.

**v1.2: June 16, 2014**

* The command `materialize` was changed to `rdb2rdf`.