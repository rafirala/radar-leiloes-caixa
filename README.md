# Radar de leilões da Caixa

**Mapa e ranking dos imóveis à venda pela Caixa (leilão, licitação e venda direta) no Paraná, em Santa Catarina e em São Paulo, com uma nota de oportunidade explicada para cada imóvel.**

Projeto independente, sem vínculo com a Caixa Econômica Federal. O dashboard está em `docs/index.html`: filtre por estado, cidade, tipo, preço e financiamento, veja os imóveis no mapa e abra cada um no site da Caixa.

## O que a ferramenta faz

1. **Lê a lista oficial da Caixa** (uma planilha por estado) e transforma o texto da descrição em colunas: tipo, área, quartos, vagas e preço por m².
2. **Localiza cada imóvel** pelo OpenStreetMap, em fases: centro da cidade, centro do bairro e endereço exato dos destaques. Localizações que caem fora do estado (cidades com o mesmo nome em outro lugar) são descartadas.
3. **Dá uma nota de 0 a 85**, sempre com o motivo:
   - até 40 pontos: desconto sobre a avaliação da própria Caixa;
   - até 15: preço do m² contra a média da cidade no FipeZAP (contexto, porque a média da cidade inclui bairros nobres e prédios novos);
   - 15: aceita financiamento;
   - até 15: modalidade. **Venda direta**: compra imediata pelo preço anunciado. **Licitação aberta**: concorrência com propostas em data marcada. **Leilão SFI**: imóvel retomado de financiamento não pago (alienação fiduciária), cujo primeiro leilão costuma partir do valor de avaliação.
4. **Marca** os 5% de maior nota como destaque e os casos fora da curva (área acima de 300 m² ou preço acima de R$ 1 milhão) como "conferir".

**Sobre a nota:** os pesos são simples e visíveis para que você possa discordar deles; não foram validados contra preços reais de arremate ou de revenda. Financiamento e modalidade (30 dos 85 pontos) medem **facilidade de compra**, não preço bom. O desconto parte da avaliação da própria Caixa, que pode estar acima ou abaixo do mercado. "Destaque" é um corte relativo: sempre haverá 5% no topo, mesmo numa lista fraca.

**Sobre o mapa:** os pontos com endereço exato estão no lugar certo; os demais ficam no centro do bairro ou da cidade, espalhados de propósito para não se empilharem, e o balão de cada um avisa "local aproximado".

## Retrato da lista de 22/10/2026

- 3.275 imóveis: 2.694 em SP, 434 no PR e 147 em SC. A maioria são apartamentos (2.131) e casas (913).
- Desconto mediano de 39% sobre o valor de avaliação; só 310 imóveis aceitam financiamento.
- Em Santa Catarina, boa parte aparece com 0% de desconto: são imóveis em "Leilão SFI", cujo primeiro leilão costuma começar pelo valor de avaliação.

## O que a planilha não diz

Se o imóvel está ocupado, se há dívidas de IPTU ou de condomínio e quem paga cada custo. Isso está no edital de cada imóvel. **Nota alta é um convite para olhar o imóvel, não uma recomendação de compra.**

## Como atualizar

Todo dia o `src/baixar_caixa.py` pede as listas oficiais, uma requisição simples por estado e um estado por hora (SC 6h, SP 7h, PR 8h):
`https://venda-imoveis.caixa.gov.br/listaweb/Lista_imoveis_PR.csv` (e SC, SP), salvas em `dados/bruto/`.
A Caixa protege o site contra robôs; se a resposta vier da proteção e não da planilha, o arquivo antigo fica e nada
é publicado. A ferramenta não tenta contornar essa proteção.

Às 08:05 o `src/publicar_auto.py` confere se há lista nova, deixa fora do site o estado com lista de mais de 7 dias, roda as etapas abaixo e publica
no GitHub Pages. Se os imóveis de um estado caírem mais de 30% de um dia para o outro, ele não publica (algo veio errado).

Para rodar à mão:

```bash
pip install -r requirements.txt
python src/baixar_caixa.py    # baixa as listas -> dados/bruto/
python src/ler_caixa.py       # lê as planilhas -> dados/imoveis.csv
python src/geocodificar.py    # localiza (1 consulta por segundo; usa cache)
python src/oportunidades.py   # notas -> docs/dados_mapa.json
python src/montar_mapa.py     # docs/index.html
```

O preço de mercado vem da [planilha de séries históricas do FipeZAP](https://downloads.fipe.org.br/indices/fipezap/fipezap-serieshistoricas.xlsx), salva como `dados/bruto/fipezap_series.xlsx`.

## Fontes

Lista de imóveis: [Caixa Econômica Federal](https://venda-imoveis.caixa.gov.br) · preço de mercado: [Índice FipeZAP](https://www.fipe.org.br/pt-br/indices/fipezap/) · localização: © colaboradores do [OpenStreetMap](https://www.openstreetmap.org/copyright) (Nominatim) · contornos dos estados: IBGE. Elaboração própria. Usei assistentes de IA para escrever e revisar o código.

---

## English summary

**Caixa auction radar.** A map and ranking of the ~3,300 properties that Brazil's largest mortgage bank (Caixa) is selling through auctions and direct sales in three states, each with an explained opportunity score: discount versus the bank's own appraisal, price per m² versus the city average (FipeZAP index), mortgage eligibility and sale type. Built with Python (parsing the official lists, geocoding with OpenStreetMap/Nominatim in rate-limited phases with state-boundary checks) and a Leaflet dashboard. The official lists are fetched once a day with one plain request per state and the map republishes itself when a newer list arrives (with a sanity check that blocks publishing if the count drops more than 30%); if the bank's bot protection answers instead of the file, the run stops: the tool never bypasses that protection. A high score is an invitation to look, not investment advice.

*Autor / Author:* Rafael Irala · [linkedin.com/in/rafael-irala](https://www.linkedin.com/in/rafael-irala/)
