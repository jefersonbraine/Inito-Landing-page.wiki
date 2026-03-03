# Qualidade e CI

## Objetivo da pipeline
Garantir que toda alteração passe por:
1. Instalação limpa de dependências
2. Validação de build
3. Execução de testes
4. (Opcional) validações de lint/format

## Estado atual
Existe workflow de CI com build automatizado para push e pull request na branch principal.

## Pipeline recomendada (evolução)
- `npm ci`
- `npm run test -- --watch=false`
- `npm run build`
- (Opcional) check de formatação

## Critérios de aceite para PR
- Build passando
- Testes passando
- Mudanças documentadas na Wiki (quando aplicável)
- Issue vinculada ao PR