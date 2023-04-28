## Detalhamento

Este projeto visa a criação e manutenção de herói, vilões e poderes. Nesta pagina o desenvolvedor encontrara informações relevantes sobre este projeto, como as regras de negocio associadas ao projeto, além de informações gerais sobre ele.

## Regras de negocio

Aqui estão os detalhamento sobre as regras de negocio que envolvem este projeto e a manutenção dos mesmo

Um personagem contara com algumas informações para identificação dele para o jogador, estas informações devem ser preenchidas, a seguir vamos esses atributos:

### Atributos gerais

* Nome
* Planeta
* Clã
* Super poderes
* Nível (inicial 1)
* Experiencia atual
* Experiencia próximo nível


### Atributos de Batalha

* Strength - Força fisica
* Constitution - Resistencia
* Dexterity - Agilidade 
* Intelligence - Inteligencia
* Wisdom - Força de vontade
* Charisma - Carisma

Inicialmente teremos 30 pontos para distribuir entre esses atributos, contudo nenhum deles pode estar zerado, devendo conter pelo menos 1 ponto neles e a soma deles deve ser, para novos personagens, sempre igual a 30. Quando um personagem ganhar um novo nível ele ganhar sempre mais 5 pontos para serem distribuídos da forma que o jogador escolher nesse personagem, respeitando sempre a formula abaixo:

**total de pontos = 30 + ((nivel*5)-5)**

Para calculo de experiencia do próximo nível os cálculos serão os seguintes

** Experiencia necessária = experiencia atual + (100 * nível atual) **

Quando a experiencia necessária for atingida o valor deverá ser recalculado e um incremento ao nível deve ser feito automaticamente. 
