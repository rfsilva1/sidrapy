# Parâmetros da API Sidra para Agricultura, Pecuária e Silvicultura

Este documento consolida uma lista de tabelas e parâmetros relevantes para a consulta de dados de agricultura, pecuária e silvicultura através da API Sidra do IBGE.

## 1. Censo Agropecuário

O Censo Agropecuário é a mais ampla investigação estatística e territorial sobre a produção agropecuária do país, levantando informações sobre os estabelecimentos, sua produção, características do pessoal ocupado, emprego de irrigação, uso de agrotóxicos, entre outros temas.

### Tabela 6769 - Número de estabelecimentos agropecuários e Área dos estabelecimentos agropecuários, por tipologia, condição do produtor em relação às terras e grupos e classes de atividade

*   **Pesquisa:** Censo Agropecuário
*   **Período:** 2017
*   **Link:** [https://sidra.ibge.gov.br/tabela/6769](https://sidra.ibge.gov.br/tabela/6769)
*   **Parâmetros da API:**
    *   **Tabela (t):** `6769`
    *   **Variáveis (v):**
        *   `93`: Número de estabelecimentos agropecuários
        *   `94`: Área dos estabelecimentos agropecuários (hectares)
    *   **Classificações (c):**
        *   **Tipologia (c1):**
            *   `110239`: Total
            *   `110240`: Agricultura familiar - não
            *   `110241`: Agricultura familiar - sim
            *   `120002`: Agricultura familiar - Pronaf B
            *   `120003`: Agricultura familiar - Pronaf V
            *   `120004`: Agricultura familiar - não pronafiano
            *   `110242`: Pronamp - sim
            *   `110243`: Pronamp - não
        *   **Condição do produtor em relação às terras (c2):**
            *   `110085`: Total
            *   `110086`: Proprietário(a)
            *   `120005`: Concessionário(a) ou assentado(a) aguardando titulação definitiva
            *   `110087`: Arrendatário(a)
            *   `110088`: Parceiro(a)
            *   `110089`: Comodatário(a)
            *   `110090`: Ocupante
            *   `110091`: Produtor sem área
        *   **Grupos e classes de atividade (c125):**
            *   `110244`: Total
            *   `110245`: Produção de lavouras temporárias
            *   `110246`: Cultivo de cereais
            *   `110247`: Cultivo de algodão herbáceo e outras fibras da lavoura temporária
            *   `110248`: Cultivo de cana-de-açúcar
            *   `110249`: Cultivo de fumo
            *   `110250`: Cultivo de soja
            *   `110251`: Cultivo de oleaginosas de lavoura temporária, exceto soja
            *   `110252`: Cultivo de outros produtos da lavoura temporária
            *   `110253`: Horticultura e floricultura
            *   `110254`: Cultivo de hortaliças, legumes e outros produtos da horticultura
            *   `110255`: Cultivo de flores, folhagens e plantas ornamentais
            *   `110256`: Produção de lavouras permanentes
            *   `110257`: Cultivo de laranja
            *   `110258`: Cultivo de uva
            *   `110259`: Cultivo de frutas da lavoura permanente, exceto laranja e uva
            *   `110260`: Cultivo de café
            *   `110261`: Cultivo de cacau
            *   `110262`: Cultivo de outros produtos de lavoura permanente
            *   `110263`: Produção de sementes e mudas certificadas
            *   `110264`: Produção de sementes certificadas
            *   `110265`: Produção de mudas e outras formas de propagação vegetal, certificadas
            *   `110266`: Pecuária e criação de outros animais
            *   `110267`: Criação de bovinos
            *   `110268`: Criação de outros animais de grande porte
            *   `110269`: Criação de ovinos e caprinos
            *   `110270`: Criação de suínos
            *   `110271`: Criação de aves
            *   `110272`: Criação de outros animais
            *   `110273`: Produção florestal - florestas plantadas
            *   `110274`: Produção florestal - florestas nativas
            *   `110275`: Pesca
            *   `110276`: Pesca em água doce
            *   `110277`: Aquicultura
            *   `110278`: Aquicultura em água salgada ou salobra
            *   `110279`: Aquicultura em água doce
    *   **Níveis Territoriais (n):** `n1` (Brasil), `n2` (Grande Região), `n3` (Unidade da Federação), `n6` (Município), etc.

## 2. Produção Agrícola Municipal (PAM)

A pesquisa Produção Agrícola Municipal (PAM) investiga anualmente informações sobre área plantada, área colhida, quantidade produzida e rendimento médio das principais culturas agrícolas do país.

### Tabela 1612 - Área plantada, área colhida, quantidade produzida, rendimento médio e valor da produção das lavouras temporárias

*   **Pesquisa:** Produção Agrícola Municipal (PAM)
*   **Período:** 1974 a 2022
*   **Link:** [https://sidra.ibge.gov.br/tabela/1612](https://sidra.ibge.gov.br/tabela/1612)
*   **Parâmetros da API:**
    *   **Tabela (t):** `1612`
    *   **Variáveis (v):**
        *   `109`: Área plantada (Hectares)
        *   `216`: Área colhida (Hectares)
        *   `214`: Quantidade produzida (Toneladas)
        *   `8331`: Rendimento médio da produção (Quilogramas por Hectare)
        *   `215`: Valor da produção (Mil Reais)
    *   **Classificações (c):**
        *   **Produto das lavouras temporárias (c81):**
            *   `2690`: Total
            *   `2691`: Abacaxi
            *   `39474`: Alfafa fenada
            *   `2692`: Algodão herbáceo (em caroço)
            *   `2693`: Alho
            *   `2694`: Amendoim (em casca)
            *   `2695`: Arroz (em casca)
            *   `2696`: Aveia (em grão)
            *   `2697`: Batata-doce
            *   `2698`: Batata-inglesa
            *   `2699`: Cana-de-açúcar
            *   `39475`: Cana para forragem
            *   `2700`: Cebola
            *   `2701`: Centeio (em grão)
            *   `2702`: Cevada (em grão)
            *   `2703`: Ervilha (em grão)
            *   `2704`: Fava (em grão)
            *   `2705`: Feijão (em grão)
            *   `2706`: Fumo (em folha)
            *   `2707`: Girassol (em grão)
            *   `2708`: Juta (fibra)
            *   `2709`: Linho (semente)
            *   `2710`: Malva (fibra)
            *   `2711`: Mamona (baga)
            *   `2712`: Mandioca
            *   `2713`: Melancia
            *   `2714`: Melão
            *   `2715`: Milho (em grão)
            *   `2716`: Rami (fibra)
            *   `2717`: Soja (em grão)
            *   `2718`: Sorgo (em grão)
            *   `2719`: Tomate
            *   `2720`: Trigo (em grão)
            *   `2721`: Triticale (em grão)
    *   **Níveis Territoriais (n):** `n1` (Brasil), `n2` (Grande Região), `n3` (Unidade da Federação), `n6` (Município), etc.

## 3. Pesquisa da Pecuária Municipal (PPM)

A Pesquisa da Pecuária Municipal (PPM) fornece informações sobre os efetivos das espécies animais e a produção de origem animal.

### Tabela 74 - Produção de origem animal, por tipo de produto

*   **Pesquisa:** Pesquisa da Pecuária Municipal (PPM)
*   **Período:** 1974 a 2022
*   **Link:** [https://sidra.ibge.gov.br/tabela/74](https://sidra.ibge.gov.br/tabela/74)
*   **Parâmetros da API:**
    *   **Tabela (t):** `74`
    *   **Variáveis (v):**
        *   `290`: Produção de origem animal
        *   `291`: Valor da produção
    *   **Classificações (c):**
        *   **Tipo de produto de origem animal (c124):**
            *   `110069`: Total
            *   `110070`: Leite (Mil litros)
            *   `110071`: Ovos de galinha (Mil dúzias)
            *   `110072`: Ovos de codorna (Mil dúzias)
            *   `110073`: Mel de abelha (Quilogramas)
            *   `110074`: Casulos do bicho-da-seda (Quilogramas)
            *   `110075`: Lã (Quilogramas)
    *   **Níveis Territoriais (n):** `n1` (Brasil), `n2` (Grande Região), `n3` (Unidade da Federação), `n6` (Município), etc.

## 4. Produção da Extração Vegetal e da Silvicultura (PEVS)

A PEVS investiga as quantidades e o valor da produção oriunda do extrativismo vegetal e da silvicultura.

### Tabela 289 - Quantidade produzida e valor da produção na extração vegetal, por tipo de produto extrativo

*   **Pesquisa:** Produção da Extração Vegetal e da Silvicultura (PEVS)
*   **Período:** 1986 a 2022
*   **Link:** [https://sidra.ibge.gov.br/tabela/289](https://sidra.ibge.gov.br/tabela/289)
*   **Parâmetros da API:**
    *   **Tabela (t):** `289`
    *   **Variáveis (v):**
        *   `220`: Quantidade produzida na extração vegetal
        *   `221`: Valor da produção na extração vegetal (Mil Reais)
    *   **Classificações (c):**
        *   **Tipo de produto extrativo (c128):**
            *   `110292`: Total
            *   `110293`: 1 - Alimentícios
            *   `110294`: 1.1 - Açaí (fruto)
            *   `110295`: 1.2 - Castanha-de-caju
            *   `110296`: 1.3 - Castanha-do-pará
            *   `110297`: 1.4 - Erva-mate
            *   `110298`: 1.5 - Mangaba (fruto)
            *   `110299`: 1.6 - Palmito
            *   `110300`: 1.7 - Pequi (fruto)
            *   `110301`: 1.8 - Pinhão
            *   `110302`: 1.9 - Umbu (fruto)
            *   `110303`: 1.10 - Outros
            *   `110304`: 2 - Aromáticos, medicinais, tóxicos e corantes
            *   `110305`: 2.1 - Ipecacuanha ou poaia (raiz)
            *   `110306`: 2.2 - Jaborandi (folha)
            *   `110307`: 2.3 - Urucum (semente)
            *   `110308`: 2.4 - Outros
            *   `110309`: 3 - Borrachas
            *   `110310`: 3.1 - Caucho
            *   `110311`: 3.2 - Hevea (látex coagulado)
            *   `110312`: 3.3 - Hevea (látex líquido)
            *   `110313`: 3.4 - Mangabeira
            *   `110314`: 4 - Ceras
            *   `110315`: 4.1 - Carnaúba (cera)
            *   `110316`: 4.2 - Carnaúba (pó)
            *   `110317`: 4.3 - Outras
            *   `110318`: 5 - Fibras
            *   `110319`: 5.1 - Buriti
            *   `110320`: 5.2 - Carnaúba
            *   `110321`: 5.3 - Piaçava
            *   `110322`: 5.4 - Outras
            *   `110323`: 6 - Gomas não elásticas
            *   `110324`: 6.1 - Balata
            *   `110325`: 6.2 - Maçaranduba
            *   `110326`: 6.3 - Sorva
            *   `110327`: 7.1 - Carvão vegetal
            *   `110328`: 7.2 - Lenha
            *   `110329`: 7.3 - Madeira em tora
            *   `110330`: 8 - Oleaginosos
            *   `110331`: 8.1 - Babaçu (amêndoa)
            *   `110332`: 8.2 - Copaíba (óleo)
            *   `110333`: 8.3 - Cumaru (amêndoa)
            *   `110334`: 8.4 - Licuri (coquilho)
            *   `110335`: 8.5 - Oiticica (semente)
            *   `110336`: 8.6 - Pequi (amêndoa)
            *   `110337`: 8.7 - Tucum (amêndoa)
            *   `110338`: 8.8 - Outros
            *   `110339`: 9.1 - Pinheiro brasileiro (nó de pinho)
            *   `110340`: 9.2 - Pinheiro brasileiro (árvores abatidas)
            *   `110341`: 9.3 - Pinheiro brasileiro (madeira em tora)
            *   `110342`: 10 - Tanantes
            *   `110343`: 10.1 - Angico (casca)
            *   `110344`: 10.2 - Barbatimão (casca)
            *   `110345`: 10.3 - Outros
    *   **Níveis Territoriais (n):** `n1` (Brasil), `n2` (Grande Região), `n3` (Unidade da Federação), `n6` (Município), etc.

## 5. Levantamento Sistemático da Produção Agrícola (LSPA)

O LSPA acompanha o desempenho de uma safra ao longo do ano, com estimativas de área, produção e produtividade.

### Tabela 1613 - Área destinada à colheita, área colhida, quantidade produzida, rendimento médio e valor da produção das lavouras permanentes

*   **Pesquisa:** Levantamento Sistemático da Produção Agrícola (LSPA)
*   **Período:** 1974 a 2022
*   **Link:** [https://sidra.ibge.gov.br/tabela/1613](https://sidra.ibge.gov.br/tabela/1613)
*   **Parâmetros da API:**
    *   **Tabela (t):** `1613`
    *   **Variáveis (v):**
        *   `112`: Área destinada à colheita (Hectares)
        *   `216`: Área colhida (Hectares)
        *   `214`: Quantidade produzida (Toneladas)
        *   `8331`: Rendimento médio da produção (Quilogramas por Hectare)
        *   `215`: Valor da produção (Mil Reais)
    *   **Classificações (c):**
        *   **Produto das lavouras permanentes (c82):**
            *   `2722`: Total
            *   `2723`: Abacate
            *   `2724`: Algodão arbóreo (em caroço)
            *   `39476`: Açaí
            *   `39477`: Azeitona
            *   `2725`: Banana (cacho)
            *   `2726`: Borracha (látex coagulado)
            *   `39478`: Borracha (látex líquido)
            *   `2727`: Cacau (em amêndoa)
            *   `2728`: Café (em grão) Total
            *   `2729`: Café (em grão) Arábica
            *   `2730`: Café (em grão) Canephora
            *   `2731`: Caju
            *   `2732`: Caqui
            *   `2733`: Castanha de caju
            *   `2734`: Chá-da-índia (folha verde)
            *   `2735`: Coco-da-baía
            *   `2736`: Dendê (cacho de coco)
            *   `2737`: Erva-mate (folha verde)
            *   `2738`: Figo
            *   `2739`: Goiaba
            *   `2740`: Guaraná (semente)
            *   `2741`: Laranja
            *   `2742`: Limão
            *   `2743`: Maçã
            *   `2744`: Mamão
            *   `2745`: Manga
            *   `2746`: Maracujá
            *   `2747`: Marmelo
            *   `2748`: Noz (fruto seco)
            *   `2749`: Palmito
            *   `2750`: Pera
            *   `2751`: Pêssego
            *   `2752`: Pimenta-do-reino
            *   `2753`: Sisal ou agave (fibra)
            *   `2754`: Tangerina
            *   `2755`: Tungue (fruto seco)
            *   `2756`: Urucum (semente)
            *   `2757`: Uva
    *   **Níveis Territoriais (n):** `n1` (Brasil), `n2` (Grande Região), `n3` (Unidade da Federação), `n6` (Município), etc.