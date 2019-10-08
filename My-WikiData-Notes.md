What is Wikidata?

```SQL
#Cats
SELECT ?item ?itemLabel 
WHERE 
{
  ?item wdt:P31 wd:Q146.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```
 	
 
| First Header  | Second Header |
| ------------- | ------------- |
| wd:Q28665865  | Мyka          |
| wd:Q28792126  | Glil          |
| wd:Q28114532  | Nala          |

 