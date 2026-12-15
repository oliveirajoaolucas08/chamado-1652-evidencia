# Chamado 1652 — Ameaças, atores e o ambiente real

- **Aluno:** Paulo Jefferson João Lucas Oliveira
- **Conta GitHub:** oliveirajoaolucas08
- **Projeto:** chamado-1652-evidencia
- **Progresso:** 11 de 11 etapas validadas
- **Atualizado em:** 14/12/2026 às 23:36

## 1. O chamado

**Status:** ✅ concluída

_Preservar antes de mexer._

- **Primeira ação**: preservar evidência

## 2. Inventário

**Status:** ✅ concluída

_O que a empresa tem e o que responde._

- **Ativos listados**: 9
- **Ativo mais crítico (P1–P4)**: P1 - SRV-FILES (servidor de arquivos)

## 3. Linha do tempo

**Status:** ✅ concluída

_Ordem dos fatos com horário._

- **Hora do e-mail (HH:MM)**: 07:42
- **Hora da cifragem (HH:MM)**: 08:21

## 4. Atores

**Status:** ✅ concluída

_Quem atacou e o que queria._

- **Categoria do ator**: black hat
- **Motivação**: financeira

## 5. A ameaça

**Status:** ✅ concluída

_Vetor, mecanismo, sintoma, impacto._

- **Vetor de entrada**: phishing (2via.pdf.exe)
- **Impacto**: operação parada

## 6. Fichas

**Status:** ✅ concluída

_Oito ameaças além do ransomware._

- **8 ameaças fichadas**: phishing (e-mail falso com .exe → execução); brute force (senha repetida → conta comprometida); port scanning (varredura

## 7. Engenharia social

**Status:** ✅ concluída

_Por que ele clicou._

- **Por que clicou**: urgência + remetente parecido (financeiro@vetor-telecom-boleto.com)
- **Sinal que evitaria**: domínio diferente do oficial e anexo .pdf.exe

## 8. A tríade

**Status:** ✅ concluída

_O que foi violado, com prova._

- **Princípio mais violado**: disponibilidade
- **Prova (fato + hora)**: .locked em 08:21 no SRV-FILES: lista_assinantes.xlsx.locked e contratos_2026.docx.locked; confidencialidade com leitura

## 9. Telemetria

**Status:** ✅ concluída

_O que o SOC veria disso._

- **4 eventos ligados ao caso**: 4624 = Accepted password 07:58; 4625 = ausente (falha não registrada); 4769 = Kerberos fica para a SA2; deny = bloqueio

## 10. Superfície

**Status:** ✅ concluída

_Medir, conter, medir de novo._

- **Pings OK antes**: 3
- **Pings OK depois**: 3

## 11. Entrega

**Status:** ✅ concluída

_Dossiê + inventário._

- **Tudo entregue? (sim)**: sim

---

<sub>Registro do Chamado 1652 · Turma de Cibernética — Senac CE · atualizado em 14/12/2026 às 23:36.</sub>
