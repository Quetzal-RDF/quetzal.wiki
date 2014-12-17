LUBM Queries using OWL QL expansion.  Note queries 11 and 12 in the original benchmark are not amenable to OWL QL expansion.
* Query 1: SELECT DISTINCT  ?x
WHERE
  { ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#takesCourse> <http://www.Department0.University0.edu/GraduateCourse0> .
    ?x <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#GraduateStudent>}

* Query 2: SELECT DISTINCT  ?x ?y ?z
WHERE
  { ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#memberOf> ?z .
    ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#undergraduateDegreeFrom> ?y .
    ?z <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#subOrganizationOf> ?y .
    ?x <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#GraduateStudent>}

* Query 3: SELECT DISTINCT  ?x
WHERE
  { ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#publicationAuthor> <http://www.Department0.University0.edu/AssistantProfessor0>}

* Query 4: SELECT DISTINCT  ?x ?y1 ?y2 ?y3
WHERE
  {   { ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#headOf> <http://www.Department0.University0.edu>}
    UNION
      { ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#worksFor> <http://www.Department0.University0.edu>}
      { ?unbound_0 <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#advisor> ?x}
    UNION
      { ?x <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#FullProfessor>}
    UNION
      { ?x <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#AssistantProfessor>}
    UNION
      { ?x <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#AssociateProfessor>}
    ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#emailAddress> ?y2 .
    ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#telephone> ?y3 .
    ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#name> ?y1
  }
* Query 5: SELECT DISTINCT  ?x
WHERE
  {   { ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#headOf> <http://www.Department0.University0.edu>}
    UNION
      { ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#memberOf> <http://www.Department0.University0.edu>}
    UNION
      { ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#worksFor> <http://www.Department0.University0.edu>}}

* Query 6: SELECT DISTINCT  ?x
WHERE
  {   { ?x  <http://www.w3.org/1999/02/22-rdf-syntax-ns#type>  <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#UndergraduateStudent> .}
    UNION
      { ?x  <http://www.w3.org/1999/02/22-rdf-syntax-ns#type>  <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#ResearchAssistant> .}
    UNION
      { ?x  <http://www.w3.org/1999/02/22-rdf-syntax-ns#type>  <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#Student> .}
    UNION
      { ?x  <http://www.w3.org/1999/02/22-rdf-syntax-ns#type>  <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#GraduateStudent> .}
  }
* Query 7: SELECT DISTINCT  ?x ?y
WHERE
  { ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#takesCourse> ?y .
    <http://www.Department0.University0.edu/AssociateProfessor0> <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#teacherOf> ?y}

* Query 8: SELECT DISTINCT  ?x ?y ?z
WHERE
  {   { ?x <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#UndergraduateStudent>}
    UNION
      { ?x <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#ResearchAssistant>}
    UNION
      { ?x <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#GraduateStudent>}
    ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#memberOf> ?y .
    ?y <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#subOrganizationOf> <http://www.University0.edu> .
    ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#emailAddress> ?z
  }

* Query 9: SELECT DISTINCT  ?x ?y ?z
WHERE
  { ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#advisor> ?y .
    ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#takesCourse> ?z .
    ?y <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#teacherOf> ?z}

* Query 10: SELECT DISTINCT  ?x
WHERE
  { ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#takesCourse> <http://www.Department0.University0.edu/GraduateCourse0>}

* Query 13: SELECT DISTINCT  ?x
WHERE
  {   { ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#undergraduateDegreeFrom> <http://www.University0.edu>}
    UNION
      { ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#mastersDegreeFrom> <http://www.University0.edu>}
    UNION
      { ?x <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#doctoralDegreeFrom> <http://www.University0.edu>}}

* Query 14: SELECT DISTINCT  ?x
WHERE
  { ?x  <http://www.w3.org/1999/02/22-rdf-syntax-ns#type>  <http://www.lehigh.edu/~zhp2/2004/0401/univ-bench.owl#UndergraduateStudent> .}
