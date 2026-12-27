# Adehun

**Adehun** (pronúncia: *a-de-HUM*, do iorubá *àdéhùn*: acordo, pacto) é um orquestrador de assinaturas sequenciais de um mesmo PDF por várias pessoas, via assinador Gov.br (`assinador.iti.br`).

## O que é

A cada passo da cadeia de assinaturas, o Adehun executa validação *fail-closed* antes de aceitar o documento para a pessoa seguinte:

- Verificação de prefixo byte a byte em relação ao PDF anterior
- Validação de `ByteRange` da assinatura PAdES
- Lista branca estrita do delta incremental

## Porte e arquitetura

- **Porte:** tamanho P com horizonte M
- **Stack:** Rust (Axum) + SQLite
- **Validador PAdES:** serviço externo em contêiner separado, sem rede externa
- **Licença:** `AGPL-3.0`

## Conformidade GOST

Este projeto adota a norma **[GOST](https://gost.2lp.in)** e o perfil **[Lilya](https://lilya.2lp.in)** (`2.3.0`).

```bash
cccp check --strict
```

Desenvolvido com carinho travesti e rigor de engenharia no ecossistema [lumen.pink](https://lumen.pink).
