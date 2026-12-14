# NexoOS

Sistema operacional experimental para desktop, arquitetura x86-64.

## Estado atual

Primeiro marco: inicialização UEFI com Limine e kernel freestanding em C.
A imagem ISO será produzida automaticamente pelo GitHub Actions.

## Compilar localmente

No Linux, instale GNU Make, Git, Clang/LLVM, curl, xorriso e ferramentas básicas de compilação. Depois execute:

```sh
make
```

O artefato esperado é `nexoos-x86_64.iso` (quando o pipeline estiver concluído).

## Próximos marcos

- [ ] Inicialização UEFI x86-64
- [ ] Saída gráfica inicial
- [ ] Entrada de teclado
- [ ] Entrada de mouse
- [ ] Gerenciador de memória
- [ ] Interface desktop

Este projeto é independente e não contém código proprietário do Windows.
