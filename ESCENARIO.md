**ESCENARIO**  
Un grupo de jóvenes está desarrollando una nueva red social innovadora,
estructurada como un grafo no dirigido. En este grafo, los vértices
representan a los usuarios y las aristas indican las relaciones de
amistad entre ellos. Uno de los desafíos principales que enfrentan es
gestionar el rápido crecimiento de nuevos usuarios que se unen a la
plataforma.

Para mejorar la experiencia del usuario y fomentar las interacciones
sociales, necesitan implementar una función que recomiende posibles
nuevas amistades según los intereses en común. Se debe identificar las
comunidades que contengan los mismos intereses para así, poder
recomendarle al usuario un grupo adecuado de amigos. De esta manera, se
asegura que las sugerencias de amistad sean relevantes y útiles dentro
del contexto de cada subgrupo.  
  
Por otro lado, se quiere agregar la posibilidad de que además se realice
las recomendaciones en base a los amigos de los amigos del usuario,
aprovechando las conexiones existentes para sugerir personas con las que
el usuario aún no está conectado, pero con las que comparte amigos en
común.

Además, uno de los jóvenes entiende que es fundamental que estas
recomendaciones se presenten en un orden específico: de mayor a menor
cantidad de amigos en común. Esta ordenación es necesaria, ya que la
probabilidad de que dos personas quieran conectarse aumenta si tienen
más amigos en común. Por lo tanto, los usuarios deberían ver primero
aquellas recomendaciones que tengan el mayor número de amigos
compartidos.

**Se desea:**

1.  Implementa en la clase apropiada, un método que, recomiende amigos
    en base a intereses en común (teniendo en cuenta subgrafos de
    usuarios con los mismos intereses).

2.  Implementa en la clase apropiada, un método que, dado un usuario,
    retorne recomendaciones de amigos, indicando la cantidad de amigos
    que tienen en común y en orden.
