<h1 align="center">Galaxy on Fire 3D · Android</h1>

<p align="center">
  O clássico jogo de nave do iPhone, rodando nativamente em celulares, tablets e Android TV.
</p>

<p align="center">
  <a href="https://discord.gg/the-kaamo-club-galaxy-on-fire-226528541368385536"><img src="https://img.shields.io/badge/Discord-The%20Kaamo%20Club-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://github.com/Alberwood/gof3d-android/releases"><img src="https://img.shields.io/github/downloads/Alberwood/gof3d-android/total?color=brightgreen" alt="Downloads"></a>
  <a href="https://github.com/Alberwood/gof3d-android/releases/latest"><img src="https://img.shields.io/github/v/release/Alberwood/gof3d-android" alt="Release"></a>
</p>

<p align="center">
  <b><a href="https://github.com/Alberwood/gof3d-android/releases/latest">⬇ Baixe a última versão</a></b>
</p>

> 🇺🇸 English version: [README.md](README.md)

Sobre
----------------

O **Galaxy on Fire 3D** foi lançado pela FISHLABS para iPhone e iPod touch. Este projeto é um **loader**: um app Android
que roda a versão original de iOS do jogo (1.1.5 ou 1.1.6) no seu aparelho, em tela cheia, com som, música, salvamento,
controles de toque e controles físicos.

**O APK não contém o jogo.** Você precisa da sua própria cópia, obtida legalmente, do arquivo de iOS do jogo (`.ipa`, veja
[Instalação](#instalação)).

Recursos
----------------

### Jogo
- O jogo inteiro, dos menus e do Hangar às 13 missões, nas versões de iOS **1.1.5** e **1.1.6**.
- 3D em tela cheia na resolução nativa da tela, com os controles de voo, o radar e o painel de armas levados às bordas.
- Progresso salvo no aparelho.

### Controles
- Os controles de toque do próprio jogo, adaptados a telas largas (direcional, turbo, botão de tiro maior, painel de armas, pausa).
- Controles Bluetooth/USB, ativados sozinhos quando você conecta um. Testados com o Z-Dragon e o Z-Pad ZP-150 do Zeebo,
  o controle Pro do Nintendo Switch e controles genéricos.
- Nos menus, os analógicos ou o direcional movem um cursor e o **A** toca onde ele aponta.
- **Tela de mapeamento de botões**: veja a função de cada botão e troque, separadamente para cada controle.
- Dois toques seguidos no **Voltar** do Android fecham o jogo.

### Extras
- Idiomas: English, Deutsch, Español, Français, Italiano, além de **português do Brasil**, **português de Portugal**,
  polonês, russo, chinês (simplificado e tradicional) e árabe (traduções não oficiais).
- Recursos online que não existem mais (OpenFeint, "More Games", compra de créditos na 1.1.6) desativados.
- Capturas de tela por um atalho no controle.
- Funciona em aparelhos que só rodam apps de 64 bits, como os Samsung e Pixel mais recentes.

### Android TV
- Aparece na tela inicial da TV com banner próprio e é jogado com controle.
- O HUD, a moldura do radar e os botões dos menus ficam afastados das bordas, para que TVs que cortam a imagem não os
  escondam. O fundo continua ocupando a tela toda. Veja `margem` em [Configurações](#configurações).
- Segurar o **Select** por 2 segundos abre a tela de configurações.

Requisitos
----------------

- Android 8.0 ou mais novo, aparelho ARM (32 ou 64 bits), ou Android TV 8.0 ou mais novo.
- Cerca de 60 MB livres para o IPA e o jogo extraído.
- A sua própria cópia do jogo: o **`.ipa`** de iPhone/iPod do Galaxy on Fire 3D, versão **1.1.5** ou **1.1.6**, decriptado.

Instalação
----------------

1. Baixe o APK na [última versão](https://github.com/Alberwood/gof3d-android/releases/latest) e instale.
2. Crie a pasta `GOFiOS` no armazenamento interno do aparelho e copie o `.ipa` para ela
   (por exemplo `GOFiOS/GalaxyOnFire.ipa`).
3. Abra o app e permita o acesso aos arquivos.
4. A primeira abertura extrai o jogo, o que leva alguns segundos. As próximas são rápidas. Se você trocar o `.ipa`,
   ele é extraído de novo automaticamente.

Configurações
----------------

**Toque longo no ícone do app → Configurações**, ou segure o **Select** do controle por 2 segundos.

| Opção | O que faz |
|---|---|
| Idioma | Idioma do jogo (na primeira vez, segue o do sistema) |
| Depuração | Grava um log de cada sessão para relatar problemas |
| Mapear botões | Mostra o controle conectado; aperte um botão para ver ou trocar a função dele. Segure **Start** por 2 s para sair |

Ao salvar as configurações, o jogo fecha para aplicá-las.

**Margem da TV:** `margem=` no `GOFiOS/config.txt` define quanto (de 0 a 10, em % de cada lado) o HUD, a moldura do
radar e os botões dos menus ficam afastados das bordas. O padrão é 5 nas TVs e 0 nos celulares. Se as linhas do radar
ainda encostarem nas bordas da sua TV, aumente; se sobrar espaço demais, diminua. No celular, mantenha 0: a área de
toque dos controles na tela não acompanha a margem.

Controles
----------------

### Na tela de toque

Os controles do próprio jogo: direcional à esquerda, tiro, turbo e painel de armas à direita, pausa no alto. O toque
também funciona em todos os menus.

### Com controle

Nos menus:

| Botão | Ação |
|---|---|
| Direcional ou qualquer analógico | Move o cursor |
| A | Toca onde o cursor aponta |

Em voo:

| Botão | Ação |
|---|---|
| Analógico esquerdo | Pilotar |
| A | Atirar |
| B | Turbo |
| X | Míssil |
| Y | Trocar arma |
| Start | Pausa |
| R + Y | Captura de tela |

Os botões podem ser trocados em **Configurações → Mapear botões**.

Pastas
----------------

| Pasta | Conteúdo |
|---|---|
| `GOFiOS/` | Coloque aqui o `.ipa` do jogo. |
| `GOFiOS/app/` | O jogo extraído. |
| `GOFiOS/save/` | O seu progresso. **Faça cópia** para não perder o save. |
| `GOFiOS/config.txt` | Configurações do loader. |
| `GOFiOS/pads.txt` | O seu mapeamento de botões de cada controle. |
| `GOFiOS/lang/` | Arquivos de idioma. |
| `GOFiOS/screenshots/` | Capturas de tela. |
| `GOFiOS/logs/` | Logs (só com a Depuração ligada). |

Para recomeçar, apague `app` (o jogo é extraído de novo). Apagar `save` apaga o seu progresso.
Desinstalar o app não remove a pasta `GOFiOS`.

Limitações conhecidas
----------------

- OpenFeint, placares online e "More Games" não funcionam (ficam escondidos).
- Na 1.1.6 não é possível comprar créditos; o jogo se comporta como a 1.1.5.
- Testado principalmente numa tela de celular 20:9 e numa TV 16:9; telas com outro formato podem ter pequenas diferenças de layout.

Relatando problemas
----------------

Abra uma [issue](https://github.com/Alberwood/gof3d-android/issues) ou pergunte no servidor do Discord, informando:

- modelo do aparelho e versão do Android;
- versão do loader e versão do jogo (1.1.5 ou 1.1.6);
- o que aconteceu e como repetir (capturas de tela ajudam);
- o log: ligue **Configurações → Depuração**, repita o problema e envie os arquivos mais recentes de `GOFiOS/logs`.

Créditos
----------------

- **FISHLABS**, pelo Galaxy on Fire.
- A **comunidade do Galaxy on Fire no Discord** — [The Kaamo Club](https://discord.gg/the-kaamo-club-galaxy-on-fire-226528541368385536).
- A tradução para português do Brasil é baseada na versão do Zeebo.
- Nos aparelhos só 64 bits o loader usa o [Dynarmic](https://github.com/azahar-emu/dynarmic) (0BSD), com
  [oaknut](https://github.com/merryhime/oaknut), [mcl](https://github.com/azahar-emu/mcl), [{fmt}](https://github.com/fmtlib/fmt)
  e [robin-map](https://github.com/Tessil/robin-map) (MIT), e a libc++ do LLVM (Apache 2.0 com exceção LLVM).
- **Alberwood**, autor do loader.

---

<sub>Galaxy on Fire é marca da FISHLABS Entertainment GmbH / Deep Silver FISHLABS. Este projeto não é afiliado, endossado
nem patrocinado por elas e não distribui nenhum arquivo do jogo. Os autores não promovem nem apoiam a pirataria: use a sua
própria cópia do jogo, obtida legalmente.</sub>
