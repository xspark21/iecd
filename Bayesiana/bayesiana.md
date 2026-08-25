# Apuntes de resumen | Bayesiana

## definiciones

1. `parametro`: se considera variable aleatoria por lo que tiene asociada una distribucion de probabilidad
2. `hiperparametro`: el parametro de la distribucion que a su vez modela a otro parametro (ej: si $\mu$ sigue una normal, los parametros de esa normal son hiperparametros)
3. `a priori`: la creencia inicial sobre un parametro antes de ver los datos
4. `verosimilitud`: que tan compatibles son los datos observados con un valor especifico del parametro
5. `a posteriori`: la creencia actualizada del parametro despues de ver los datos

## Introducción

la estadistica bayesiana nace del **teorema de bayes** junto con tratar de resolver el problema de la probabilidad inversa y se considera que los **parametros** tienen una distribucion asociada y que no son constantes; a las creencias iniciales se les llama **distribuciones a priori**, éstas son hipotesis acerca de cómo postulamos inicialmente una distribucion. Por ejemplo, la **Distribución Normal** tiene dos **parametros**, $\mu$ y $\sigma^2$, convencionalmente se dice que $\mu$ sigue una **Distribución Normal** y $\tau$, que es el parametro de precision: $\frac{1}{\sigma^2}$ sigue una **distribucion gamma** y los parametros de éstas distribuciones se llaman **hiperparametros**, pero q tiene de relevante esto?

pues al igual que en el **teorema de bayes** que trata de hallar la causa dado el efecto, la **distribucion a posteriori** es **proporcional** a la multiplicacion de la **distribucion a priori** y la **funcion de verosimilitud**. Normalmente la **distribucion a posteriori** no tiene _forma cerrada_, esto significa que no se puede calcular directamente por lo que las constantes no se consideran y se dice que dos funciones son **proporcionales** si existe una constante que los diferencia (ya que lo que nos interesa es la funcion que depende tanto de la **muestra** como de los **parametros**)

> algunos libros pueden escribirlo de esta forma

$$\pi(\theta \mid x) = \frac{f(x \mid \theta) \pi(\theta)}{\int_{\Theta} f(x \mid \theta) \pi(\theta) \, d\theta}$$

## Algunas notas de contextualizacion

Alguna vez he escuchado _"los datos siguen una distribucion normal"_ lo cual en términos prácticos es comun salvo por el hecho de que los datos son lo que son, "datos", la verdad que subyace tras ellos es imposible de hallar y los modelos usuales tratan de ajustarse a la realidad por lo que formalmente el modelo se adapta a la forma de los datos. en estadistica frecuentista los *parametros* son la verdad que subyace a los datos y son de naturaleza desconocida y fija. Para la vision bayesiana, lo que cambia es nuestra percepcion de la verdad y que los modelos deben ser adaptativos conforme la realidad se va conociendo, a modo de ilustracion: conocer a una persona y tener un prejuicio de ella es algo bayesiano puesto que a medida que pasa el tiempo podemos confiar más o no en esa persona y si fuera frecuentista la persona es como es por solo lo q me ha mostrado ser

## Recordar notaciones

Para este resumen se usará

- proporcional: $\propto$
- distribucion a priori: $P(\theta)$
- funcion de verosimilitud: $P(X \mid \theta)$
- distribucion a posteriori: $P(\theta \mid X)$
- constante de normalizacion: $P(X)$

## Sobre las a prioris

existen varias que contienen propositos y ciertas ventajas/desventajas dependiendo del contexto, a modo de resumen tenemos:

- **`Conjugada`**: cuando se multiplica con la verosimilitud se produce una posteriori de la misma familia distribucional
> permite un cálculo exacto y rápido sin simulaciones, pero resulta muy rígida y limita la flexibilidad del modelo
- **`Informativa`**: se usa conocimiento previo acerca del contexto para poder construir la a priori con ciertos hiperparametros que den forma inicialmente
> es ideal para muestras pequeñas al usar estudios previos, aunque puede sesgar el resultado si la creencia es errónea
- **`No informativa`**: evita tener inlfuencia sobre la posteriori usando una distribucion casi equiprobable (e.g, uniforme)
> ofrece máxima incertidumbre al dejar una forma con poca influencia, sin embargo no incorpora el conocimiento que subyace al fenomeno o estudio
- **`Jeffreys`**: metodo que usa la cantidad de informacion de fisher para poder concluir una a priori
> busca una construccion objetiva e invariante ante transformaciones, pero puede ser impropia, dificil de derivar y no incorpora conocimiento previo útil ademas puede ser dificil de interpretar en el contexto del problema

## a Posteriori
> es la distribucion de probabilidad de los parametros y el resultado de evidenciar lo que creo (a priori) y lo que es (verosimilitud)

Es la distribucion que modela la causa subyacente al fenomeno dado el efecto.

$$P(\theta \mid X) = \frac{P(X \mid \theta) P(\theta)}{P(X)}$$

donde $P(\theta \mid X)$ se lee como la probabilidad de conocer el parametro dadas las observaciones

nota: cuando los datos tienden al infinito, la distribucion a priori deja de tener influencia respecto de la posteriori, esto es en efecto cierto, debido a que la posteriori se basa en la verosimilitud de la densidad y considerando que el estimador maximo verosimil es el mejor de los estimadores solo que requiere muchos datos para ser insesgado (o alguna informacion previa para muestras pequeñas), haciendo una analogia, la distribucion a posteriori es en esencia un estimador maximo verosimil móvil de los parametros que cuando n tiende al infinito, su a priori pierde inlfuencia y se vuelve al mismo nivel que un modelo frecuentista


## Familia exponencial

es una reparametrizacion que permite trabajar con distribuciones de una misma forma general y si se puede reescribir en forma de familia exponencial ésta heredá sus propiedades

> algunas distribuciones conocidas que pertenecen: normal, poisson, exponencial, binomial, gamma

la forma general es:

$$f(x \mid \theta) = h(x) \, g(\theta) \, \exp\left(\sum_{i} \eta_i(\theta) \, T_i(x)\right)$$

donde los términos:

- $h(x)$: depende solo de los datos
- $g(\theta)$: depende solo del parametro, actua como normalizador
- $\eta(\theta)$: el parámetro **canónico**, una transformacion de $\theta$
- $T(x)$: el **estadistico suficiente**

sobre las propiedades:

- **estadistico suficiente de dimension fija**: no importa cuantos datos tenga la muestra, $T(x)$ siempre tiene el mismo tamaño, por eso resume toda la info util sin crecer con n
- **momentos via derivadas**: la media y varianza salen de derivar el log de $g(\theta)$ (o su inverso), en vez de calcular la esperanza a mano cada vez
- **conjugacion natural**: como ya venia diciendo, la a priori conjugada sale directo de esta forma, por eso la posteriori queda en la misma familia
- **maxima entropia**: dado un conjunto de restricciones (e,g. media y varianza fijas), la distribucion de la familia exponencial es la que asume menos informacion extra, es la mas "neutral" posible

es relevante porque:

1. si la **a priori** tiene la misma forma funcional que la parte que depende de $\theta$ en la verosimilitud, el producto $P(X \mid \theta) P(\theta)$ mantiene esa misma forma, por eso las familias exponenciales son las que naturalmente generan *a prioris conjugadas*
2. el metodo de *Jeffreys* usa directamente esta estructura junto con la *informacion de fisher* para construir una a priori de forma casi automatica

## Distribuciones Propias e Impropias

la definicion de una distribucion impropia es 

- $P(\theta) \geq 0, \forall \theta \in \Theta$ 
- $\int_{\Theta} P(\theta) \ d\theta = \infty$

si la priori es impropia la a posteriori será propia sí y solo sí se cumple que la constante de normalizacion es finita:

$$\int_{\Theta} P(X \mid \theta) P(\theta) \, d\theta < \infty$$

por lo que la a posteriori integrará 1

en algunas ocasiones se dice que la a priori es proporcional a 1, esto implica que será propia o impropia dependiendo de cómo están acotados el espacio de los parametros, si estan en todos los reales (no acotados) es impropia pero si por el contrario tiene valores fijos es propia 

# Resumen

la logica basica de bayesiana en tres pasos:

1. planteas una *a priori* $P(\theta)$ segun lo que crees inicialmente del parametro
2. observas los datos y calculas la *verosimilitud* $P(X \mid \theta)$
3. combinas ambas para obtener la *a posteriori* $P(\theta \mid X) \propto P(X \mid \theta) P(\theta)$



<!-- 

RELACIONAR LA RAZON DEL PQ LA MODA (MAP) ES EL UNICO ESTIMADOR QUE SE PUEDE SACAR DE LA POSTERIORI Y ES PQ ES UNA DISTRIBUCION MOVIL EN LA QUE A MEDIDA QUE LOS DATOS EVIDENCIAN LA FORMA DEL PARAMETRO MEDIANTE SIMULACIONES, SI ES VERDADERO LA MODA DETERMINA ESE VALOR Y SI ES FALSO TENEMOS COLAS PESADAS

EL MAP ES TAMBIEN UN ESTIMADOR MAXIMO VEROSIMIL REGULARIZADO POR LO ANTERIOR

>