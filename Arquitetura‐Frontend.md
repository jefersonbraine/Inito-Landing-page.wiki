# Arquitetura Frontend

## Base técnica atual
- Bootstrap via `bootstrapApplication`
- Componente raiz standalone
- Router provider preparado
- Configuração strict de TypeScript e templates

## Estrutura sugerida de pastas
```text
src/
  app/
    core/        # serviços singleton, providers globais, interceptors
    shared/      # componentes reutilizáveis, diretivas, pipes, UI base
    features/    # seções funcionais da landing (hero, features, faq, cta...)
    layout/      # header, footer, wrappers
    pages/       # composições de página (ex: home)
```

## Convenções
- Componentes standalone por padrão
- Inputs tipados e explícitos
- Evitar lógica complexa em template
- Separar responsabilidade visual e responsabilidade de dados

## Estado e reatividade
- Preferir Signals para estado local de UI
- Computed para derivação de estado
- Effects apenas quando necessário para efeitos colaterais