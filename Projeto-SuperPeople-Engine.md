## Descrição:

Esse projeto é responsável por conter as regras de batalha para o projeto SuperPeople.

## Regras de Batalha:

1. Batalha ocorrerá por turnos
2. O primeiro a atacar respeitará a seguinte ordem:
a) O mais rápido ataca primeiro (maior destreza)
b) Caso os números de destreza empatem, o que tiver o maior nível atacará primeiro
c) Caso os números de destreza e níveis empatem, o que tiver maior força atacará
d) Caso todos valores anteriores empatarem, será decidido randomicamente

3. O dano por turno será calculado da seguinte maneira:
a) O dano será igual á multiplicação da força e da destreza (força * destreza)

4. O montante de vida do campeão será calculado com base nos atributos força, resistência e nível, funcionando da seguinte maneira:
a) O valor base do cálculo é 100
b) a fórmula de cálculo da vida será como segue: 100 + ((força + resistência) * nível)

5. O primeiro campeão que chegar a 0 perde.
