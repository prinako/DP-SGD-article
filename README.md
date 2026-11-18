# DP-SGD na comunicação semântica de texto

Rascunho do artigo individual de estudo prático para o PPGCC/UFPA. O trabalho
compara o ajuste do receptor DeepSC com SGD e DP-SGD sob diferentes relações
sinal-ruído. O [repositório do experimento](https://github.com/prinako/DP-SGD)
contém o código e as instruções de execução com uv.

## Editar e compilar

No Overleaf, selecione **Artigo.tex** como documento principal e **pdfLaTeX**
como compilador. A bibliografia BibTeX está em **Referencias/referencias.bib**.
As figuras finais podem ser adicionadas em **Figuras/** e as tabelas em
**Tabelas/**.

Para compilar localmente com TeX Live e latexmk, execute na raiz:

```bash
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build Artigo.tex
```

O PDF é gerado em **build/Artigo.pdf**.

## Incorporar o piloto

1. Registre o commit do [código do experimento](https://github.com/prinako/DP-SGD),
   as divisões de dados e a procedência do transmissor, do receptor inicial e
   do tokenizador. O rascunho segue o protocolo disponível no
   [commit 46ee588](https://github.com/prinako/DP-SGD/tree/46ee5888d06f10f20b7c2cf4b95790ced7f73932).
2. Use **run.json** para preencher as configurações executadas e o orçamento
   \((\varepsilon,\delta)\). Use **metrics.json** para informar a assinatura
   do chrF++ e a revisão do modelo de embeddings.
3. Use **summary.csv** para apresentar as médias por SNR e as diferenças
   pareadas DP-SGD menos SGD. Use **trials.csv** para descrever a variação
   entre realizações do canal. Uma execução de treinamento por braço permite
   descrever apenas a variação do canal.
4. Complete a discussão, a conclusão e os resumos com os resultados
   observados. Confirme o limite de páginas e as exigências de entrega da
   disciplina antes de finalizar.
