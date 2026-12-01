# ALGORITMO DE DIJKSTRA - LISTA DE ADJACENCIA

Atividade avaliativa da disciplina **Resolucao de Problemas de Grafos**.

Implementacao do algoritmo de Dijkstra em Python, em cima da representacao de grafo por **lista de adjacencia**.

## INTEGRANTES

- BRUNO HENRIQUE FURLAN - RA: 2078272
- FELIPE VICENTE - RA: 2027906
- ALESSANDRO JUNIOR - RA: 2022983

## FUNCOES DO GRAFO

`inserir_vertice`, `remover_vertice`, `inserir_aresta` (com peso), `remover_aresta`, `calcular_grau`, `verificar_aresta`, `listar_vizinhos_vertice`, `verificar_percurso` e `mostrar_grafo`.

As arestas tem peso (guardado no dicionario `pesos`). Pesos negativos nao sao aceitos, pois o Dijkstra nao funciona com eles.

## FUNCOES DO DIJKSTRA

| Funcao | O que faz |
|---|---|
| `dijkstra(origem)` | Calcula a menor distancia da origem ate todos os vertices e guarda de qual vertice cada um foi alcancado |
| `montar_caminho(anteriores, destino)` | Monta o caminho da origem ate o destino |
| `mostrar_distancias(origem)` | Opcao 10 do menu: mostra custo e caminho ate todos os vertices |
| `menor_caminho(origem, destino)` | Opcao 11 do menu: mostra o menor caminho e o custo total entre dois vertices |

## COMO EXECUTAR

```bash
python lista_adjacencia.py
```
