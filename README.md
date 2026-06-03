# Algunas Estimaciones Hantavirus cluster relacionado a crucero, multipais

A continuación, se presentan diversas estimaciones basadas en escenarios propuestos, con el fin de fomentar la discusión sobre la dinámica del brote que actualmente concita el interés de expertos, medios de comunicación y la comunidad científica en general.

La primera de estas estimaciones aborda la necesidad de determinar el tamaño probable del brote al 8 de mayo, utilizando la información disponible.

# Tamaño probable del brote a 08 de mayo de 2026

A continuación, se presentan diversas estimaciones basadas en escenarios propuestos para abrir la discusión sobre la dinámica del brote que, actualmente, concita el interés de expertos, medios de comunicación y la comunidad científica.

La primera de estas estimaciones surge de la necesidad de determinar el tamaño probable del brote al 8 de mayo con la información disponible. Esto permite contrastar la transmisión persona a persona (P-P), documentada previamente, como una hipótesis central de estudio. Bajo este contexto, se asume que los casos índices identificados inicialmente provienen de una fuente externa al crucero, mientras que el resto de la población actúa como un grupo expuesto a dichos casos.

Para explorar esta hipótesis de transmisión P-P al interior de la embarcación, se definieron varios escenarios de Tasa de Ataque Secundaria (SAR). Se tomó como referencia principal el estudio prospectivo de Ferrés et al. (2007) @ferres2007 realizado en Chile, el cual analizó 76 casos índice y 476 contactos domésticos de personas con síndrome cardiopulmonar por hantavirus (SCPH). Dicho estudio reportó una SAR global en el hogar del 3.4%, una SAR del 17.6% entre parejas sexuales y apenas un 1.2% en contactos domésticos no íntimos.

Con base en la evidencia disponible:

- SAR 1.2% - @ferres2007
- SAR 3.4% - contacto doméstico no íntimo @ferres2007
- SAR 17.6% - contacto íntimo/pareja sexual @ferres2007
- SAR 5% - evento social @martinez2020

Asumiendo una distirbución binomial con parametros N expuestos y p = SAR, el numero de casos esperados se puede encontrar mediante un perfil de máxima verosimilitud *(ver descripción metodológica al final)*. 

![](grafico_profile.png){fig-align="center"}

## Resultados

- *Escenarios 1.2% y 3.4%:* las modas de 8 casos con intervalos \[8–9\] y \[8–11\] confirman que estos escenarios sitúan los datos observados en el límite inferior o exterior de su distribución. Son poco probables ya que estas cifras ya son documentadas y si se considera que el seguimiento de contactos aún no está cerrado, se da la posibilidad de producirsen mas casos.

- *Escenario 5.0% — evento social cerrado (Martínez et al., 2020):* la moda de 9 casos con intervalo \[8–14\] es el escenario más directamente extrapolable al contexto del crucero. Un buque de expedición con espacios comunes compartidos durante semanas reproduce razonablemente las condiciones de la fiesta de cumpleaños de Epuyén: espacio cerrado, caso sintomático, contacto no íntimo pero sostenido. Este escenario es compatible con los datos actuales y proyecta un brote final de entre 8 y 14 casos, con moda en 9. Si el brote se mantiene en ese rango al cierre del período de incubación máximo, podria ser consistente con transmisión P-P limitada y sin superpropagación.

- *Escenario 17.6% — pareja íntima (Ferrés et al., 2007):* la moda de 27 casos con intervalo \[19–36\] representa el escenario de mayor transmisión biológicamente documentado para virus Andes. Es relevante porque a bordo de un crucero de expedición con camarotes compartidos entre parejas o grupos familiares, algunos contactos podrían aproximarse a este nivel de intimidad. Si los casos adicionales que emerjan en los próximos días superan el límite superior del escenario del 5% (\>14 casos), este escenario de 17.6% pasaría a ser el más compatible con los datos.

## Anexo metodologico

Con el propósito de estimar el tamaño plausible del brote de virus Andes en el MV Hondius, se construyeron perfiles de verosimilitud basados en un modelo binomial, asumiendo un número fijo de susceptibles de N = 145 (total de personas a bordo menos los dos casos índice de probable origen zoonótico) y cuatro escenarios de tasa de ataque secundaria (SAR) derivados de la literatura primaria sobre transmisión interhumana de virus Andes: 1.2% (contacto doméstico no íntimo), 3.4% (hogar general) y 17.6% (pareja íntima), todos extraídos del estudio prospectivo de Ferrés et al. @ferres2007; y 5.0%, correspondiente a la SAR calculada para el primer evento de superpropagación del brote de Epuyén 2018–2019 (5 casos entre aproximadamente 100 asistentes a una reunión social en espacio cerrado), reportado por Martínez et al. @martinez2020. Para cada escenario se calculó la función de verosimilitud

$$L(k \mid N = 145, \text{SAR}) = \binom{145}{k} \text{SAR}^{k} (1 - \text{SAR})^{145 - k}$$

donde k representa el número de casos secundarios posibles desde el mínimo observado (k = 6) hasta el máximo teórico (k = 145). La verosimilitud relativa se obtuvo normalizando cada perfil respecto a su valor máximo, y se definió como región de plausibilidad al 95% el conjunto de valores de k para los cuales la verosimilitud relativa es mayor o igual a exp(−1.92) = 0.147, criterio equivalente al intervalo de confianza basado en perfil de verosimilitud sin supuestos de normalidad. El tamaño total del brote se expresó sumando los casos secundarios estimados a los dos casos índice. Todos los análisis se realizaron en R versión 4.4.


