# SafeRoute — protótipo funcional (IHC · UFABC)

**O que é.** O SafeRoute é um app web (PWA) de navegação a pé e por transporte público pensado para a segurança das mulheres. Em vez de mostrar só a rota mais rápida, mostra até 3 rotas com uma nota de 0 a 100 e explica o motivo da nota (iluminação, movimento de pessoas, tipo de via e ocorrências). Não exige conta e guarda os dados só no aparelho.

Projeto do Grupo 15 da disciplina Interação Humano-Computador (UFABC, profa. Juliana Braga): Bruno Toledo Bispo, Eduardo Dal Molin Morales, João Guilherme de Matos Faria, Julia Muniz Carvalho e Yasmin Monteiro Marques dos Santos.

- App publicado: https://juliamunizcarvalh0.github.io/Safe-Route-/
- Protótipo de design (Figma): https://www.figma.com/design/ecQ5FSuyg8GgQhoMjhkH9R
- Quadro do projeto (Trello): https://trello.com/b/cTBWtsVg/ihc

## Como executar
Não há build nem dependências para instalar: HTML + CSS + JavaScript. Leaflet e as fontes já estão em `vendor/` e `fonts/`.

1. **Mais simples:** abra o link do app publicado, no celular ou no computador. Para instalar, use "Adicionar à tela inicial" do navegador (opcional).
2. **Localmente:** baixe ou clone o repositório e sirva a pasta por HTTP, por exemplo `python3 -m http.server 8000`, e abra `http://localhost:8000`. A localização, o service worker e a instalação como PWA só funcionam em `http://localhost` ou HTTPS.
3. **Pacote sem servidor:** a entrega da disciplina inclui `SafeRoute_Prototipo_HTML5.zip`, uma versão empacotada que abre direto do arquivo (`index.html`), sem servidor.

Requer internet para mapa, busca e rotas (OpenStreetMap, Nominatim, OSRM e Overpass). Testado no Chrome (Chromium); Safari e iOS ainda não foram testados.

Modo discreto: o app abre como calculadora; digite `1234` e toque em "=".

## Recursos
O app é o protótipo **real** do design feito no Figma: busca de endereços, mapa interativo, rotas a pé com score de segurança, navegação, SOS, relatos, rede de apoio e acessibilidade de verdade (tamanho de letra, alto contraste, botões grandes, linguagem simples).

## O que é real
- Mapa interativo (tiles do OpenStreetMap) e busca de endereços (Nominatim, com Photon de reserva).
- Rotas a pé (OSRM), até 3 alternativas.
- Iluminação, comércio aberto e tipo de via vindos do OpenStreetMap (Overpass) alimentam o score.
- GPS real (com sua permissão), voz (Web Speech), vibração, ligação (190/180/192/100) e WhatsApp.
- Preferências, contatos, relatos e histórico salvos só no aparelho; exportar JSON e apagar tudo (LGPD).

## Transporte público (ônibus, metrô e trem)
Em **Rotas › Transporte público** o app monta viagens com dados abertos (GTFS da SPTrans via Transitous) e dá uma nota de segurança para cada **calçada** e cada **ponto de embarque/desembarque**, destacando o ponto mais frágil. O interior do veículo não é avaliado.
O **tempo real dos ônibus** (Olho Vivo) exige o proxy da pasta [`worker/`](worker/README.md): o token da SPTrans fica só lá, nunca no site.
Cobertura: Grande São Paulo. Metrô e trem dependem de estarem no feed GTFS usado pelo Transitous; se faltarem, o app avisa e mostra os pontos próximos.

## O que é simulado / limites (importante para o relatório)
- **Ocorrências e relatos de exemplo são dados ilustrativos**, não estatísticas oficiais (SSP-SP etc.). Cobrem só a Grande São Paulo; fora dela o score ignora esse critério e avisa.
- **Não há servidor**: avisos e SOS abrem o WhatsApp/telefone com a mensagem pronta e dependem do toque da usuária. Não há áudio/localização ao vivo para terceiros.
- A caminhada começa em **simulação** (×1, ×4, ×10) para poder demonstrar; o **GPS real** é opcional no painel.
- Serviços gratuitos (Nominatim, OSRM, Overpass) têm limites de uso e podem ficar lentos; para uso real, hospede os seus.
- O score é apoio à decisão, não garantia de segurança. O app não substitui o 190.

## Estrutura
`index.html` · `css/app.css` (tokens do Figma) · `js/` (`router`, `store`, `net`, `score`, `map`, `screens/*`) · `sw.js` e `manifest.webmanifest` (PWA).
Modo discreto: abre como calculadora; digite `1234` e toque em "="

Créditos: © OpenStreetMap contributors, Leaflet (BSD-2), fontes DM Sans e Fraunces (OFL).
