# Mapeamento de uso e cobertura do solo — QGIS e QField

Projeto demonstrativo de organização de dados espaciais para monitoramento ambiental e preparação de amostras, integrante do portfólio de Joel Feitosa.

## Estrutura

| Camada | Registros |
|---|---:|
| Área de estudo | 1 |
| Uso e cobertura do solo | 44 |
| Amostras de treinamento | 120 |
| Amostras de validação | 42 |
| Áreas de alteração | 9 |
| Controle de campo | 44 |

Sete classes temáticas: floresta nativa, silvicultura, agricultura, pastagem, solo exposto, área urbanizada e corpos hídricos. Amostras de treinamento e validação pertencem a polígonos diferentes; relações por UUID e formulários de coleta.

## Utilização

Pacote: `Uso_Cobertura_Solo_QGIS_QField_Joel_Feitosa.zip`. Após disponibilização, extraia o QGZ e o GeoPackage juntos. SRC EPSG:31982. Validado no QGIS 3.40.6; QField móvel e sincronização não testados.

**Dados exclusivamente sintéticos. Não houve processamento de imagens orbitais, treinamento de modelo de IA nem avaliação de acurácia científica.**
