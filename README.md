Sentinel-2 NDVI Pipeline: Cloud-Native Geospatial Analysis
Este repositório apresenta um pipeline automatizado em Python para a extração e processamento do Índice de Vegetação por Diferença Normalizada (NDVI) utilizando dados do Sentinel-2 (L2A). O projeto foca na eficiência computacional e no suporte a profissionais de análises ambientais e biologia, eliminando o fluxo tradicional de download manual de grandes volumes de dados.

O sistema utiliza o padrão STAC (SpatioTemporal Asset Catalogs) para realizar buscas dinâmicas e o processamento de Cloud Optimized GeoTIFFs (COGs), permitindo que apenas os pixels necessários da Área de Interesse (AOI) sejam processados em memória.

Arquitetura e Bibliotecas
A solução foi estruturada sobre o ecossistema geoespacial moderno do Python:

pystac_client: Interface de comunicação com a API Earth Search (AWS Element 84) para consulta de metadados e ativos.

GeoPandas: Gestão de dados vetoriais, operações de bounding box e padronização de Sistemas de Referência de Coordenadas (CRS).

rioxarray: Extensão do Xarray para manipulação de rasters, permitindo o Lazy Loading de bandas espectrais e reprojeções on-the-fly.

Shapely: Motor geométrico para definição e manipulação de polígonos de recorte.

Matplotlib: Renderização de outputs visuais e mapas de calor para validação técnica.

Pipeline de Processamento
O fluxo de execução segue rigorosamente as seguintes etapas técnicas:

Definição da AOI: Parametrização da área de estudo via GeoJSON ou coordenadas geográficas.

Consulta STAC: Filtro dinâmico por coleção, data, geometria e cobertura máxima de nuvens.

Acesso Remoto: Recuperação dos links das bandas Red (B04) e NIR (B08) via metadados do ativo.

Alinhamento Espacial: Reprojeção da geometria vetorial para o CRS nativo do raster e recorte (clip) seletivo.

Cálculo Matricial: Aplicação da álgebra de mapas para derivação do NDVI, ignorando valores nulos ou inválidos.

Exportação: Persistência do resultado em GeoTIFF de 32-bit e geração de gráfico diagnóstico.
