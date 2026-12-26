# Norte — suas finanças em uma só rota

Aplicativo web progressivo (PWA) de finanças pessoais para organizar dívidas, dividir a renda, realizar viagens, acompanhar investimentos e consórcios e construir um plano para sair da Uber.

**Endereço público:** https://herculeshenrique.github.io/norte-financas/

## Acesso protegido

- Os dados financeiros do pacote estão em `data/vault.js`, cifrados com **AES-256-GCM**.
- A chave de 256 bits **não está neste repositório**. Ela é entregue separadamente ao proprietário no fragmento `#acesso=…` de um link pessoal, que o navegador não envia ao GitHub.
- Ao abrir o link pessoal pela primeira vez, o pacote é decifrado localmente no aparelho usando WebCrypto. Sem a chave, o site mostra apenas a tela “Conteúdo protegido”.
- Depois de desbloqueado, o estado financeiro fica salvo apenas no armazenamento local do aparelho. Não há conta online nem sincronização automática entre aparelhos; use **Conexões → Exportar backup JSON / Importar backup** para transferir dados.
- O repositório não contém senhas bancárias, tokens ou dados em texto claro.

## O que tem no app

- **Visão geral:** patrimônio, entradas, destinos do dinheiro, próximo passo, resumo de dívidas, viagem em foco, mercado e ofertas.
- **Meu dinheiro:** contas, recebimentos, gastos, extrato, regra de divisão da renda e importação CSV.
- **Dívidas:** simulador Avalanche x Snowball, cronograma, juros e sugestão de aporte.
- **Investimentos:** carteira manual, cotações públicas, simulador de trades fictício e juros compostos.
- **Viagens:** metas, aportes, projeção e radar de ofertas.
- **Consórcios:** acompanhamento de parcelas e comparador com financiamento.
- **Plano de saída:** reserva de transição, renda nova, tarefas e histórico real de custos da Uber.
- **Conexões e privacidade:** fontes, backup, restauração e reinício.

## Estrutura e atualização

O repositório guarda o pacote protegido em `norte-financas-site.zip` e o workflow `.github/workflows/publicar-norte.yml`. A cada push ou execução diária agendada (06:23, horário de Brasília), o GitHub Actions descompacta o pacote, executa `tools/atualizar_dados.py` para renovar `data/market-snapshot.json` e `data/deals-snapshot.json` e publica o site no GitHub Pages. Assim, cotações e ofertas chegam atualizadas ao PWA sem precisar de um servidor próprio. O botão **Atualizar** do app recarrega a versão pública mais recente; sem internet, o PWA usa o último cache disponível.

Fontes públicas: brapi, Yahoo Finance, AwesomeAPI, Banco Central (SGS), Melhores Destinos, Passageiro de Primeira e Google Notícias. Cotações podem ter atraso e nada disso é recomendação de investimento.

## Avisos importantes

- O Norte não é banco, corretora, administradora de consórcios nem consultoria de investimentos.
- O acesso automático a contas bancárias e ao Serasa não está ativo; exigiria um provedor regulado, consentimento e credenciais configuradas em um servidor.
- Este é um PWA estático: não há backend próprio neste repositório. A parte protegida é o pacote de dados, e cada aparelho mantém a própria cópia local.
- Este projeto não é afiliado à Uber.
