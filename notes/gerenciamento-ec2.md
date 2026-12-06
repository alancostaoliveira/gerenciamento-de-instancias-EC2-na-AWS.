# Anotações do laboratório: gerenciamento de instâncias EC2

## Objetivo

Praticar a criação, o acesso, a operação, o monitoramento e a limpeza de uma instância Amazon EC2. EC2 (Elastic Compute Cloud) fornece capacidade computacional virtual configurável na AWS.

## Conceitos principais

- **AMI:** imagem que define o sistema operacional e a configuração inicial da instância.
- **Tipo de instância:** determina recursos de computação, memória, armazenamento e rede. Escolha de acordo com a carga de trabalho.
- **Par de chaves:** permite autenticação SSH em instâncias Linux quando esse método de acesso é usado. A chave privada deve permanecer protegida.
- **VPC e sub-rede:** definem a rede na qual a instância é executada. Uma sub-rede pública, por si só, não garante acesso pela internet: também são necessárias rotas e regras de rede apropriadas.
- **Grupo de segurança:** firewall stateful associado à instância ou à interface de rede. Permita somente o tráfego necessário.
- **Armazenamento:** volumes EBS são persistentes e independentes do ciclo de vida de computação da instância; o armazenamento de instância é temporário e seus dados podem ser perdidos quando a instância é encerrada.
- **Perfil de instância IAM:** fornece credenciais temporárias para a instância acessar serviços AWS. Prefira permissões mínimas necessárias a credenciais estáticas.
- **Estados:** `pending` e `running` representam inicialização e execução; `stopping` e `stopped`, a parada; `shutting-down` e `terminated`, o encerramento. Uma instância encerrada não pode ser reiniciada.

## Roteiro de prática

### 1. Planejar

1. Selecione uma região e confirme que a conta tem permissões para os recursos necessários.
2. Escolha uma AMI mantida e um tipo de instância adequado ao exercício.
3. Decida se o acesso será feito por SSH ou AWS Systems Manager Session Manager.
4. Planeje a VPC, a sub-rede, o grupo de segurança e o armazenamento antes de iniciar.
5. Confira preços e limites aplicáveis à conta e à região.

### 2. Configurar o acesso e a rede

- Para SSH, permita a porta 22 somente a partir do seu endereço IP confiável; não abra o acesso para toda a internet.
- Considere o Session Manager para evitar a exposição de uma porta de administração. A instância precisa dos pré-requisitos de IAM e conectividade exigidos pelo serviço.
- Associe um perfil IAM à instância quando ela precisar acessar outros serviços AWS. Não coloque chaves de acesso permanentes dentro da instância.
- Se precisar de acesso pela internet, confirme o endereço IP público, as rotas da sub-rede, a conectividade do gateway e as regras de saída.
- O endereço IPv4 público atribuído automaticamente pode mudar após parar e iniciar a instância. Planeje o uso de um endereço estável apenas quando necessário.

### 3. Criar e acessar

Na consola AWS, abra **EC2 > Instâncias > Executar instâncias** e revise a AMI, o tipo, a rede, o grupo de segurança, o armazenamento e o perfil IAM antes de iniciar.

Para uma instância Linux acessada por SSH, use o usuário padrão da AMI (por exemplo, `ec2-user` em algumas imagens Amazon Linux ou `ubuntu` em imagens Ubuntu). O nome correto depende da imagem. Proteja a chave privada e use a documentação da AMI para confirmar o usuário.

### 4. Acompanhar e operar

Com AWS CLI configurada para a conta e a região corretas, estes comandos ajudam a consultar e operar uma instância:

```bash
aws ec2 describe-instances --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID"

aws ec2 describe-instance-status --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID" --include-all-instances

aws ec2 stop-instances --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID"

aws ec2 start-instances --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID"
```

Confirme o ID e a região antes de executar comandos que alteram o estado. `stop-instances` e `start-instances` afetam a disponibilidade da carga de trabalho.

No console ou na CLI, acompanhe o estado da instância e as verificações de status. Use métricas do CloudWatch para observar CPU e outras métricas relevantes; métricas e alarmes devem corresponder ao objetivo e à frequência de monitoramento necessária.

### 5. Encerrar o laboratório

1. Guarde somente os dados que precisam ser mantidos e confirme onde estão armazenados.
2. Pare a instância se ainda precisar preservar seu estado e seus volumes persistentes.
3. Encerre a instância quando não precisar mais dela; o encerramento é irreversível para aquela instância.
4. Verifique volumes EBS, snapshots, endereços IP, imagens, balanceadores e outros recursos criados durante o exercício. Remova os que não forem mais necessários, respeitando a política de retenção.
5. Revise o faturamento e confirme que não restaram recursos cobrados.

Parar uma instância normalmente interrompe a cobrança de computação enquanto ela está parada, mas não necessariamente interrompe cobranças de armazenamento e outros recursos associados. Consulte os preços atuais da AWS para a região e os recursos usados.

## Diagnóstico rápido

| Sintoma | O que verificar |
| --- | --- |
| SSH expira | Estado e verificações da instância, IP público, rota da sub-rede, regras do grupo de segurança, firewall local e chave/usuário da AMI. |
| SSH recusa a conexão | Serviço SSH na instância, porta permitida e endereço de destino correto. |
| Session Manager não conecta | Perfil IAM, permissões necessárias, agente e conectividade com os endpoints do Systems Manager. |
| Instância não inicia | Limites da conta, capacidade disponível na zona, configuração da AMI e mensagens de estado da instância. |
| Aplicação não responde | Logs da aplicação, portas, regras de rede, uso de CPU/memória e espaço em disco. |

## Aprendizados e boas práticas

- A instância é apenas uma parte da solução: rede, armazenamento e identidade são igualmente importantes.
- Grupos de segurança devem seguir o princípio do menor privilégio; acesso administrativo amplo aumenta a exposição.
- Parar não é o mesmo que encerrar. Parar preserva a instância e geralmente seus volumes EBS; encerrar remove a instância e pode remover volumes configurados para exclusão junto com ela.
- Endereços públicos, volumes e recursos auxiliares têm ciclos de vida e possíveis custos próprios.
- Tags como `Name`, `Projeto` e `Ambiente` facilitam organização, identificação e controle de custos.
- Automatizar operações com AWS CLI ou infraestrutura como código ajuda na repetibilidade, mas exige conferir região, conta e IDs antes de aplicar mudanças.

## Lista de verificação

- [ ] Região, AMI e tipo de instância escolhidos de acordo com o objetivo.
- [ ] Rede, grupo de segurança e método de acesso revisados.
- [ ] Permissões IAM limitadas ao necessário.
- [ ] Tags e armazenamento definidos.
- [ ] Estado e verificações de status confirmados.
- [ ] Dados necessários preservados.
- [ ] Instância e recursos auxiliares parados, encerrados ou removidos conforme necessário.
- [ ] Custos e recursos restantes revisados.
