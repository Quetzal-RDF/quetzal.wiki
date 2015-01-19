* Query 1: PREFIX  rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

SELECT DISTINCT  ?var1
WHERE
  { <http://dbpedia.org/tv/wayside/waysideEn.xml&xvar>
              rdf:type  ?var1 .
  }

* Query 2: PREFIX  dc:   <http://purl.org/dc/elements/1.1/>
PREFIX  rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX  dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX  foaf: <http://xmlns.com/foaf/0.1/>
PREFIX  dbpedia-prop: <http://dbpedia.org/property/>
PREFIX  xsd:  <http://www.w3.org/2001/XMLSchema#>
PREFIX  rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX  space: <http://purl.org/net/schemas/space/>

SELECT  ?var4 ?var8 ?var10
WHERE
  { ?var5  dbpedia-owl:thumbnail  ?var4 ;
           rdf:type              dbpedia-owl:Person ;
           rdfs:label            "Aleister Crowley"@en ;
           foaf:page             ?var8 .
    OPTIONAL
      { ?var5  foaf:homepage  ?var10 . }
  }

* Query 3: PREFIX  dc:   <http://purl.org/dc/elements/1.1/>
PREFIX  :     <http://dbpedia.org/resource/>
PREFIX  rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX  dbpedia2: <http://dbpedia.org/property/>
PREFIX  foaf: <http://xmlns.com/foaf/0.1/>
PREFIX  dbo:  <http://dbpedia.org/ontology/>
PREFIX  owl:  <http://www.w3.org/2002/07/owl#>
PREFIX  xsd:  <http://www.w3.org/2001/XMLSchema#>
PREFIX  dbpedia: <http://dbpedia.org/>
PREFIX  rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX  skos: <http://www.w3.org/2004/02/skos/core#>

SELECT  ?var5 ?var6 ?var9 ?var8 ?var4
WHERE
  {   { :Treehouse_of_Horror_XX
                  ?var5      ?var6 .
        ?var6     foaf:name  ?var8 .
      }
    UNION
      { ?var9  ?var5      :Treehouse_of_Horror_XX ;
               foaf:name  ?var4 .
      }
  }

* Query 4: PREFIX  rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX  dbpp: <http://dbpedia.org/property/>
PREFIX  foaf: <http://xmlns.com/foaf/0.1/>
PREFIX  rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

SELECT DISTINCT  ?var3 ?var4 ?var5
WHERE
  {   { ?var3  <seires/ytreporp/gro.aidepbd//:ptth>   <kraP_htouS/ecruoser/gro/lrup//:ptth> ;
               <eman/1.0/faof/moc.snlmx//:ptth>     ?var4 ;
               <tnemmoc#amehcs-fdr/10/0002/gro.3w.www//:ptth>  ?var5 ;
               <epyt#sn-xatnys-fdr-22/02/9991/gro.3w.www//:ptth>      <kroW/ygolotno/gro.aidepbd//:ptth> .
      }
    UNION
      { ?var3  <seires/ytreporp/gro.aidepbd//:ptth>    ?var8 .
        ?var8  <tcerider/ytreporp/gro.aidepbd//:ptth>  <kraP_htouS/ecruoser/gro/lrup//:ptth> .
        ?var3  <eman/1.0/faof/moc.snlmx//:ptth>      ?var4 ;
               <tnemmoc#amehcs-fdr/10/0002/gro.3w.www//:ptth>   ?var5 ;
               <epyt#sn-xatnys-fdr-22/02/9991/gro.3w.www//:ptth>   <kroW/ygolotno/gro.aidepbd//:ptth> .
      }
  }

* Query 5: PREFIX  dc:   <http://purl.org/dc/elements/1.1/>
PREFIX  :     <http://dbpedia.org/resource/>
PREFIX  dbpedia2: <http://dbpedia.org/property/>
PREFIX  foaf: <http://xmlns.com/foaf/0.1/>
PREFIX  rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX  owl:  <http://www.w3.org/2002/07/owl#>
PREFIX  xsd:  <http://www.w3.org/2001/XMLSchema#>
PREFIX  dbpedia: <http://dbpedia.org/>
PREFIX  rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX  umbelCountry: <http://umbel.org/umbel/sc/IndependentCountry>
PREFIX  skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX  umbelBus: <http://umbel.org/umbel/sc/Business>

SELECT DISTINCT  ?var0 ?var1 ?var2 ?var3 ?var5 ?var6 ?var7 ?var10
WHERE
  { ?var0  rdfs:comment  ?var1 ;
           foaf:page     <http://en.wikipedia.org/wiki/Richmond_%28electoral_district%29> .
    OPTIONAL
      { ?var0  skos:subject  ?var6 . }
    OPTIONAL
      { ?var0  dbpedia2:industry  ?var5 . }
    OPTIONAL
      { ?var0  dbpedia2:location  ?var2 . }
    OPTIONAL
      { ?var0  dbpedia2:locationCountry  ?var3 . }
    OPTIONAL
      { ?var0  dbpedia2:locationCity  ?var9 ;
               dbpedia2:manufacturer  ?var0 .
      }
    OPTIONAL
      { ?var0  dbpedia2:products  ?var11 ;
               dbpedia2:model     ?var0 .
      }
    OPTIONAL
      { ?var0  <http://www.georss.org/georss/point>  ?var10 . }
    OPTIONAL
      { ?var0  rdf:type  ?var7 . }
  }

* Query 6: PREFIX  dc:   <http://purl.org/dc/elements/1.1/>
PREFIX  :     <http://dbpedia.org/resource/>
PREFIX  rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX  dbpedia2: <http://dbpedia.org/property/>
PREFIX  foaf: <http://xmlns.com/foaf/0.1/>
PREFIX  owl:  <http://www.w3.org/2002/07/owl#>
PREFIX  xsd:  <http://www.w3.org/2001/XMLSchema#>
PREFIX  dbpedia: <http://dbpedia.org/>
PREFIX  rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX  skos: <http://www.w3.org/2004/02/skos/core#>

SELECT  ?var2 ?var4
WHERE
  {   { ?var2  rdf:type             <http://dbpedia.org/ontology/Settlement> ;
               dbpedia2:population  ?var4 .
        FILTER ( xsd:integer(?var4) > 54 )
      }
    UNION
      { ?var2  rdf:type              <http://dbpedia.org/ontology/Settlement> ;
               dbpedia2:populationUrban  ?var4 .
        FILTER ( xsd:integer(?var4) > 54 )
      }
  }

* Query 7: PREFIX  rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX  foaf: <http://xmlns.com/foaf/0.1/>

SELECT  *
WHERE
  { ?var2  <http://www.w3.org/1999/02/22-rdf-syntax-ns#type>  <http://dbpedia.org/ontology/Settlement> ;
           rdfs:label            "Djanet"@en .
    ?var6  <http://www.w3.org/1999/02/22-rdf-syntax-ns#type>  <http://dbpedia.org/ontology/Airport> .
      { ?var6  <http://dbpedia.org/ontology/city>  ?var2 . }
    UNION
      { ?var6  <http://dbpedia.org/ontology/location>  ?var2 . }
      { ?var6  <http://dbpedia.org/property/iata>  ?var5 . }
    UNION
      { ?var6  <http://dbpedia.org/ontology/iataLocationIdentifier>  ?var5 . }
    OPTIONAL
      { ?var6  foaf:homepage  ?var6_home . }
    OPTIONAL
      { ?var6  <http://dbpedia.org/property/nativename>  ?var6_name . }
  }

* Query 8: PREFIX  dc:   <http://purl.org/dc/elements/1.1/>
PREFIX  :     <http://dbpedia.org/resource/>
PREFIX  rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX  dbpedia2: <http://dbpedia.org/property/>
PREFIX  foaf: <http://xmlns.com/foaf/0.1/>
PREFIX  owl:  <http://www.w3.org/2002/07/owl#>
PREFIX  xsd:  <http://www.w3.org/2001/XMLSchema#>
PREFIX  dbpedia: <http://dbpedia.org/>
PREFIX  rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX  skos: <http://www.w3.org/2004/02/skos/core#>

SELECT DISTINCT  ?var7
WHERE
  { ?var3   foaf:page             ?var7 ;
            rdf:type              <http://dbpedia.org/ontology/SoccerPlayer> ;
            dbpedia2:position     ?var16 ;
            dbpedia2:clubs        ?var8 .
    ?var8   <http://dbpedia.org/ontology/capacity>  ?var9 .
    ?var3   <http://dbpedia.org/ontology/birthPlace>  ?var31 .
    ?var31  ?var33                ?var34 .
    OPTIONAL
      { ?var3  <http://dbpedia.org/ontology/number>  ?var35 . }
    FILTER ( ( ( ?var33 = dbpedia2:populationEstimate ) || ( ?var33 = dbpedia2:populationCensus ) ) || ( ?var33 = dbpedia2:statPop ) )
    FILTER ( xsd:integer(?var34) > 7949 )
    FILTER ( xsd:integer(?var9) < 1789000 )
    FILTER ( ( ( ?var16 = "Goalkeeper"@en ) || ( ?var16 = <http://dbpedia.org/resource/Goalkeeper_%28association_football%29> ) ) || ( ?var16 = <http://dbpedia.org/resource/Goalkeeper_%28football%29> ) )
  }

* Query 9: PREFIX  dc:   <http://purl.org/dc/elements/1.1/>
PREFIX  :     <http://dbpedia.org/resource/>
PREFIX  dbpedia2: <http://dbpedia.org/property/>
PREFIX  foaf: <http://xmlns.com/foaf/0.1/>
PREFIX  rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX  owl:  <http://www.w3.org/2002/07/owl#>
PREFIX  xsd:  <http://www.w3.org/2001/XMLSchema#>
PREFIX  dbpedia: <http://dbpedia.org/>
PREFIX  rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX  umbelCountry: <http://umbel.org/umbel/sc/IndependentCountry>
PREFIX  skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX  umbelBus: <http://umbel.org/umbel/sc/Business>

SELECT DISTINCT  ?var3 ?var4 ?var2
WHERE
  {   { :United_Farmers_of_Alberta
                  dbpedia2:subsid  ?var3 .
        OPTIONAL
          { ?var2  :United_Farmers_of_Alberta  dbpedia2:parent . }
        OPTIONAL
          { :United_Farmers_of_Alberta
                      dbpedia2:divisions  ?var4 .
          }
      }
    UNION
      { ?var2  :United_Farmers_of_Alberta  dbpedia2:parent .
        OPTIONAL
          { :United_Farmers_of_Alberta
                      dbpedia2:subsid  ?var3 .
          }
        OPTIONAL
          { :United_Farmers_of_Alberta
                      dbpedia2:divisions  ?var4 .
          }
      }
    UNION
      { :United_Farmers_of_Alberta
                  dbpedia2:divisions  ?var4 .
        OPTIONAL
          { :United_Farmers_of_Alberta
                      dbpedia2:subsid  ?var3 .
          }
        OPTIONAL
          { ?var2  :United_Farmers_of_Alberta  dbpedia2:parent . }
      }
  }

* Query 10: PREFIX  dc:   <http://purl.org/dc/elements/1.1/>
PREFIX  rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX  dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX  foaf: <http://xmlns.com/foaf/0.1/>
PREFIX  dbpedia-prop: <http://dbpedia.org/property/>
PREFIX  xsd:  <http://www.w3.org/2001/XMLSchema#>
PREFIX  rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX  space: <http://purl.org/net/schemas/space/>

SELECT DISTINCT  ?var5
WHERE
  { ?var2  rdf:type              dbpedia-owl:Person ;
           dbpedia-owl:nationality  ?var4 .
    ?var4  rdfs:label            ?var5 .
    ?var2  rdfs:label            "Simone Cecchetti"@en .
    FILTER ( lang(?var5) = "en" )
  }

* Query 11: PREFIX  dc:   <http://purl.org/dc/elements/1.1/>
PREFIX  :     <http://dbpedia.org/resource/>
PREFIX  rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX  dbpedia2: <http://dbpedia.org/property/>
PREFIX  foaf: <http://xmlns.com/foaf/0.1/>
PREFIX  owl:  <http://www.w3.org/2002/07/owl#>
PREFIX  xsd:  <http://www.w3.org/2001/XMLSchema#>
PREFIX  dbpedia: <http://dbpedia.org/>
PREFIX  rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX  skos: <http://www.w3.org/2004/02/skos/core#>

SELECT  *
WHERE
  {   { <http://dbpedia.org/resource/Portal:Design/Number_of_articles>
                  rdfs:comment  ?var0 .
        FILTER ( lang(?var0) = "en" )
      }
    UNION
      { <http://dbpedia.org/resource/Portal:Design/Number_of_articles>
                  foaf:depiction  ?var1 .
      }
    UNION
      { <http://dbpedia.org/resource/Portal:Design/Number_of_articles>
                  foaf:homepage  ?var2 .
      }
  }

* Query 12: PREFIX  dc:   <http://purl.org/dc/elements/1.1/>
PREFIX  :     <http://dbpedia.org/resource/>
PREFIX  rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX  dbpedia2: <http://dbpedia.org/property/>
PREFIX  foaf: <http://xmlns.com/foaf/0.1/>
PREFIX  owl:  <http://www.w3.org/2002/07/owl#>
PREFIX  xsd:  <http://www.w3.org/2001/XMLSchema#>
PREFIX  dbpedia: <http://dbpedia.org/>
PREFIX  rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX  skos: <http://www.w3.org/2004/02/skos/core#>

SELECT  ?var6 ?var8 ?var10 ?var4
WHERE
  { ?var4  skos:subject  :Tropical_fish ;
           foaf:name     ?var6 .
    OPTIONAL
      { ?var4  rdfs:comment  ?var8 .
        FILTER ( lang(?var8) = "en" )
      }
    OPTIONAL
      { ?var4  rdfs:comment  ?var10 .
        FILTER ( lang(?var10) = "de" )
      }
  }

* Query 13: PREFIX  rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX  dbo:  <http://dbpedia.org/ontology/>
PREFIX  rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>

SELECT DISTINCT  ?var2 ?var3
WHERE
  { ?var2  rdf:type    dbo:Wrestler ;
           rdfs:label  ?var3 .
    FILTER regex(str(?var3), "sep", "i")
  }

* Query 14: PREFIX  dc:   <http://purl.org/dc/elements/1.1/>
PREFIX  :     <http://dbpedia.org/resource/>
PREFIX  rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX  dbpedia2: <http://dbpedia.org/property/>
PREFIX  foaf: <http://xmlns.com/foaf/0.1/>
PREFIX  owl:  <http://www.w3.org/2002/07/owl#>
PREFIX  xsd:  <http://www.w3.org/2001/XMLSchema#>
PREFIX  dbpedia: <http://dbpedia.org/>
PREFIX  rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX  skos: <http://www.w3.org/2004/02/skos/core#>

SELECT  ?var3 ?var4 ?var5
WHERE
  {   { dbpedia2:imageName
                  ?var3  ?var4 .
        FILTER ( ( ( ( ( str(?var3) = "http://www.w3.org/2000/01/rdf-schema#label" ) && ( lang(?var4) = "en" ) ) || ( ( str(?var3) = "http://dbpedia.org/ontology/abstract" ) && ( lang(?var4) = "en" ) ) ) || ( ( str(?var3) = "http://www.w3.org/2000/01/rdf-schema#comment" ) && ( lang(?var4) = "en" ) ) ) || ( ( ( str(?var3) != "http://dbpedia.org/ontology/abstract" ) && ( str(?var3) != "http://www.w3.org/2000/01/rdf-schema#comment" ) ) && ( str(?var3) != "http://www.w3.org/2000/01/rdf-schema#label" ) ) )
      }
    UNION
      { ?var5  ?var3  dbpedia2:imageName .
        FILTER ( ( str(?var3) = "http://dbpedia.org/ontology/owner" ) || ( str(?var3) = "http://dbpedia.org/property/redirect" ) )
      }
  }

* Query 15: PREFIX  rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT  ?var1
WHERE
  {   { ?var1  rdfs:label  "1981 albums"@en . }
    UNION
      { ?var1  rdfs:label  "1981 albums"@en . }
    FILTER ( ( ( ( ( regex(str(?var1), "http://dbpedia.org/resource/") || regex(str(?var1), "http://dbpedia.org/ontology/") ) || regex(str(?var1), "http://www.w3.org/2002/07/owl") ) || regex(str(?var1), "http://www.w3.org/2001/XMLSchema") ) || regex(str(?var1), "http://www.w3.org/2000/01/rdf-schema") ) || regex(str(?var1), "http://www.w3.org/1999/02/22-rdf-syntax-ns") )
  }

* Query 16: PREFIX  dc:   <http://purl.org/dc/elements/1.1/>
PREFIX  rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX  dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX  foaf: <http://xmlns.com/foaf/0.1/>
PREFIX  dbpedia-prop: <http://dbpedia.org/property/>
PREFIX  xsd:  <http://www.w3.org/2001/XMLSchema#>
PREFIX  rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX  space: <http://purl.org/net/schemas/space/>

SELECT  ?var4
WHERE
  { ?var2  rdf:type    dbpedia-owl:Person ;
           rdfs:label  "Dan Bricklin"@en ;
           foaf:page   ?var4 .
  }

* Query 17: SELECT  *
WHERE
  { ?var1  <http://www.w3.org/1999/02/22-rdf-syntax-ns#type>  <http://dbpedia.org/ontology/Organisation> .
    ?var2  <http://dbpedia.org/ontology/foundationPlace>  <http://dbpedia.org/resource/Netherlands> .
    ?var4  <http://dbpedia.org/ontology/developer>  ?var2 ;
           <http://www.w3.org/1999/02/22-rdf-syntax-ns#type>  <http://dbpedia.org/ontology/Work> .
  }

* Query 18: PREFIX  rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX  dbpprop: <http://dbpedia.org/property/>

SELECT  ?var0 ?var1 ?var2 ?var3
WHERE
  { ?var6  rdf:type        <http://dbpedia.org/ontology/Artist> ;
           dbpprop:name    ?var0 ;
           dbpprop:pages   ?var1 ;
           dbpprop:isbn    ?var2 ;
           dbpprop:author  ?var3 .
  }

* Query 19: PREFIX  rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT  ?var7 ?var4 ?var6 ?var5
WHERE
  { <http://localhost:8890/DAV/VAD/conductor/sparql_filters.vspx>
              ?var4  ?var5 .
    OPTIONAL
      { ?var5  rdfs:label  ?var6 . }
    FILTER ( langMatches(lang(?var6), "EN") || ( ! langMatches(lang(?var6), "*") ) )
    FILTER ( langMatches(lang(?var5), "EN") || ( ! langMatches(lang(?var5), "*") ) )
    OPTIONAL
      { ?var4  rdfs:label  ?var7 . }
  }

* Query 20: SELECT  ?var2
WHERE
  { ?var3  <http://xmlns.com/foaf/0.1/homepage>  ?var2 ;
           <http://www.w3.org/1999/02/22-rdf-syntax-ns#type>  <http://dbpedia.org/ontology/TennisLeague> .
  } 