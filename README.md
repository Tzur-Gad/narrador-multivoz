# Narrador Multivoz — Dublagem Multilíngue com 1 Ator (grátis no Kaggle)

Você narra **todos os personagens** da sua animação com a sua voz. Esta ferramenta:

1. **Troca o timbre** de cada personagem (jovem, velho, mulher, criança) — mantendo a SUA atuação, energia e ritmo
2. **Dubla em outras línguas** (inglês, espanhol, português de Portugal, francês, etc.) — mantendo a voz do personagem

Tudo com modelos open-source, rodando de graça na GPU do Kaggle.

## Como funciona

```
Sua narração (PT-BR, com atuação)
        |
        |-- MODO A: TROCA DE PERSONAGEM (voice conversion)
        |     Seed-VC converte o timbre para a voz-alvo (ex: velho.wav)
        |     -> preserva sua entonação e energia
        |
        `-- MODO B: DUBLAGEM MULTILÍNGUE
              Whisper transcreve -> NLLB traduz -> XTTS-v2 fala a tradução
              clonando a voz de referência do personagem
```

Para o resultado final (personagem X em inglês): aplica o Modo A primeiro
(cria a voz do personagem), depois o Modo B usando essa voz como referência.

## Uso no Kaggle

1. Crie uma conta em [kaggle.com](https://www.kaggle.com) (grátis)
2. Crie um Notebook novo -> Settings -> **Accelerator: GPU T4 x2** (grátis, ~30h/semana)
3. Importe o ficheiro `dublagem_multivoz_kaggle.ipynb` deste repositório (File -> Import Notebook)
4. Faça upload dos seus áudios (narração + vozes de referência) em "Add Input" ou arraste para `/kaggle/working/`
5. Rode as células na ordem. Os resultados saem em `/kaggle/working/output/`

## Preparar os áudios

| Ficheiro | O que é | Duração ideal |
|---|---|---|
| `narracao.wav` | Sua narração com a atuação do personagem | qualquer |
| `ref_personagem.wav` | Amostra limpa da voz-alvo do personagem | 10–30 s |

Dicas:
- Grave em ambiente silencioso, sem música de fundo
- A emoção do resultado = a emoção que VOCÊ colocar na narração. A IA copia, não inventa
- Vozes de referência: grave amigos/família (com consentimento) ou use vozes sintéticas livres

## Línguas suportadas (XTTS-v2)

pt, en, es, fr, de, it, nl, pl, ru, tr, cs, ar, zh, hu, ko, ja, hi

**Nota honesta sobre PT-PT:** o XTTS-v2 tende ao sotaque da voz de referência.
Para português de Portugal nativo, use uma `ref_personagem.wav` gravada por um
falante PT-PT — a tradução já sai em grafia/vocabulário europeu (célula de
tradução com `por_Latn` + pós-edição opcional).

## Modelos usados (todos open-source)

| Etapa | Modelo | Licença |
|---|---|---|
| Transcrição | faster-whisper (large-v3) | MIT |
| Tradução | facebook/nllb-200-distilled-600M | CC-BY-NC |
| TTS multilíngue + clonagem | Coqui XTTS-v2 | CPML (não-comercial)* |
| Conversão de voz | Seed-VC | MIT |

\* **Atenção:** a licença do XTTS-v2 (CPML) não permite uso comercial do output
sem acordo. Para projeto comercial, troque a célula de TTS por **F5-TTS** (MIT)
— há uma célula alternativa no notebook.

## Ética

Só clone vozes com consentimento. Não use para enganar ou se passar por outra pessoa.

## Licença

MIT (este repositório; os modelos têm as suas próprias licenças, ver tabela acima).
