<p align="center">
  <img src="docs/assets/github-banner.pt-BR.png" alt="Mudae Assistant — coleção, automação, controle" width="100%">
</p>

<h1 align="center">Mudae Assistant</h1>

<p align="center">
  <strong>Sua coleção. Seu ritmo.</strong><br>
  Um companheiro desktop para sua coleção e automações do Mudae no Windows.
</p>

<p align="center">
  <a href="https://github.com/yosafirechan/mudae-assistant-releases/releases/latest"><img src="https://img.shields.io/github/v/release/yosafirechan/mudae-assistant-releases?style=flat-square&amp;label=release&amp;color=D98298" alt="Última release publicada"></a>
  <img src="https://img.shields.io/badge/platform-Windows-724250?style=flat-square" alt="Plataforma: Windows">
  <img src="https://img.shields.io/badge/languages-PT--BR%20%2F%20EN--US-A59AA5?style=flat-square" alt="Idiomas: português do Brasil e inglês dos EUA">
</p>

<p align="center">
  <a href="https://github.com/yosafirechan/mudae-assistant-releases/releases/latest/download/MudaeAssistant-Setup.exe"><strong>Baixar para Windows</strong></a>
  &nbsp; · &nbsp;
  <a href="#primeiros-passos">Primeiros passos</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/yosafirechan/mudae-assistant-releases/releases">Notas das versões</a>
</p>

<p align="center"><a href="README.md">English</a> &nbsp; / &nbsp; <strong>Português (Brasil)</strong></p>

---

## Uma visão mais clara da sua rotina no Mudae

Explore sua coleção com o **Harem Manager**, acompanhe rolls e o status de Kakera e configure as automações que utiliza — em uma interface desktop disponível em **português e inglês**.

Este é o repositório oficial de **distribuição e documentação**. Os downloads são builds standalone para Windows; o código-fonte do aplicativo é mantido de forma privada.

### Sua coleção em destaque. Os controles ao alcance.

| Área | O que você pode fazer |
| :--- | :--- |
| **Harem Manager** | Navegar por uma coleção visual com pesquisa, filtros, favoritos e ordenação local. Trabalhar com edições locais, rascunhos, exportação e importação offline por mesclagem. |
| **AutoRoll** | Executar lotes automáticos de rolls. A versão 2.0.6 inclui os rolls extras indicados como `(+N $us)` no `$tu`, espera limitada no agendador e novas tentativas após falhas. |
| **Kakera** | Configurar cores de reação. Respostas de status `$dk` atualizam Power, custo e limite de keys sem sobrescrever o estado de claim ou rolls. |
| **Esferas** | Selecionar individualmente cada uma das dez cores de esferas, com controles em PT-BR e EN-US. |
| **Overview e configurações** | Consultar rolls disponíveis, incluindo `$us`, e valores confirmados de Power. Gerenciar configurações de servidor e canais pela interface desktop. |

<sub>Resumo baseado nas releases publicadas [1.0.31](https://github.com/yosafirechan/mudae-assistant-releases/releases/tag/v1.0.31), [1.0.34](https://github.com/yosafirechan/mudae-assistant-releases/releases/tag/v1.0.34), [2.0.0](https://github.com/yosafirechan/mudae-assistant-releases/releases/tag/v2.0.0) e [2.0.6](https://github.com/yosafirechan/mudae-assistant-releases/releases/tag/v2.0.6), considerando as restrições posteriores descritas abaixo.</sub>

## Primeiros passos

### 01 — Baixe

Obtenha o **[MudaeAssistant-Setup.exe na última release](https://github.com/yosafirechan/mudae-assistant-releases/releases/latest/download/MudaeAssistant-Setup.exe)**. A build standalone para Windows inclui o aplicativo empacotado.

### 02 — Instale ou atualize

Execute o instalador para uma instalação nova ou para atualizar uma existente. Os dados pessoais ficam fora do pacote distribuído; o fluxo de atualização publicado preserva os dados do usuário.

### 03 — Explore no seu ritmo

Comece pela sua coleção e pelas configurações relevantes para o seu servidor. Consulte as notas da versão instalada, incluindo restrições de automação e limitações conhecidas.

> **Atualizando da 2.0.2 ou 2.0.3?** Essas instalações ainda usam o helper antigo e podem exigir o fechamento manual do aplicativo ou a execução do instalador mais recente. Instalações na 2.0.4 ou superior usam o fluxo corrigido. [Leia a orientação publicada →](https://github.com/yosafirechan/mudae-assistant-releases/releases/tag/v2.0.6)

## Em destaque · 2.0.6

**Contagem mais completa de rolls, controle individual de esferas e correções nas imagens do Harem.**

- AutoRoll e Overview consideram rolls extras de `$us`; `$mk` continua informativo.
- As dez cores de esferas podem ser selecionadas individualmente.
- Imagens do Harem de origens aprovadas carregam diretamente no WebView2, com correções preventivas de scroll e cache.
- Configurações, inicialização, encerramento e comunicação entre interface e runtime receberam correções de estabilidade.

[Leia as notas completas da versão 2.0.6 →](https://github.com/yosafirechan/mudae-assistant-releases/releases/tag/v2.0.6)

## Os detalhes, quando precisar

<details>
<summary><strong>Disponibilidade e limitações conhecidas</strong></summary>

- A versão 2.0.6 **não** incluiu aceite operacional com Discord/RUN reais. A validação local publicada não garante o comportamento com os serviços reais.
- O relato de Kakera light com menos de dez keys não foi reproduzido como defeito independente. O flicker de scroll do Harem relatado em outra máquina também não foi reproduzido localmente.
- A versão 1.0.34 restaurou a sincronização de leitura do Harem, mas manteve **Aplicar ordem**, **Verificar ordem remotamente** e a importação destrutiva **replace** bloqueados até validação específica. As notas publicadas posteriormente não anunciam a remoção desses bloqueios. Edição local, rascunhos, exportação e importação offline **merge** continuam documentados.
- A disponibilidade das automações depende da identidade autenticada e da política do servidor; servidores restritos podem permitir o Harem Manager sem as automações comuns.
- O **Give** assistido foi removido na [1.0.33](https://github.com/yosafirechan/mudae-assistant-releases/releases/tag/v1.0.33).

Consulte as [releases publicadas](https://github.com/yosafirechan/mudae-assistant-releases/releases) para conhecer o comportamento e as limitações de cada versão.

</details>

<details>
<summary><strong>Atualizações e verificação dos arquivos</strong></summary>

As atualizações usam **manifesto assinado com Ed25519**, **hashes SHA-256** e uma lista de arquivos permitidos no pacote. As notas publicadas descrevem rollback e preservação dos dados do usuário. Os artefatos distribuídos excluem código-fonte, configurações pessoais, bancos de dados, credenciais e logs.

O manifesto assinado autentica os artefatos de atualização; ele **não é uma assinatura Authenticode do instalador**. As notas publicadas informam que a assinatura Authenticode não está disponível.

Instalações antigas que confiam apenas na chave Ed25519 anterior precisam de uma transição manual, seguindo o instalador e as orientações de verificação das [notas da versão 2.0.0](https://github.com/yosafirechan/mudae-assistant-releases/releases/tag/v2.0.0).

</details>

<details>
<summary><strong>Privacidade, segurança e termos</strong></summary>

Leia a [Política de Privacidade](PRIVACY.pt-BR.md), a [Política de Segurança](SECURITY.pt-BR.md) e os [Termos de Uso](TERMS_OF_USE.pt-BR.md) antes de utilizar o aplicativo. Mantenha credenciais e dados pessoais fora de issues públicas.

</details>

## Documentação e suporte

| Procurando… | Acesse |
| :--- | :--- |
| **Downloads e instruções atuais** | [Última release publicada](https://github.com/yosafirechan/mudae-assistant-releases/releases/latest) |
| **O que mudou** | [Histórico de versões](https://github.com/yosafirechan/mudae-assistant-releases/releases) |
| **Como relatar um problema** | [GitHub Issues](https://github.com/yosafirechan/mudae-assistant-releases/issues) — informe a versão e os passos para reproduzir |
| **Políticas** | [Privacidade](PRIVACY.pt-BR.md) · [Segurança](SECURITY.pt-BR.md) · [Termos de Uso](TERMS_OF_USE.pt-BR.md) |

---

<p align="center">
  <strong>Mudae Assistant</strong><br>
  <sub>Coleção · Automação · Controle</sub><br><br>
  <a href="README.md">Read in English</a>
</p>