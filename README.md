# windows-reverse-shell-lab
Este projeto tem como objetivo utilizar a ferramenta msf para obter uma shell reversa no windows
Windows Reverse Shell Lab






Sobre o projeto

Este projeto consiste na realização de um laboratório prático de segurança ofensiva, com foco na análise do comprometimento de uma máquina Windows 11 por meio de um executável contendo uma reverse shell.

O objetivo é compreender o comportamento de uma máquina comprometida, estudar técnicas de pós-exploração e escalonamento de privilégios, identificar riscos de segurança e documentar possíveis mecanismos de detecção e mitigação.

Todas as atividades são realizadas em um ambiente virtualizado, isolado e autorizado, exclusivamente para fins educacionais.

Objetivos

Compreender o funcionamento de uma reverse shell.

Analisar o comportamento de um executável malicioso.

Estudar técnicas de acesso inicial e pós-exploração.

Analisar permissões e privilégios no Windows.

Estudar técnicas de escalonamento de privilégios.

Identificar evidências de comprometimento.

Mapear comportamentos ao framework MITRE ATT&CK.

Documentar medidas de detecção e mitigação.

Ambiente do laboratório

Máquina

Sistema operacional

Endereço IP

Função

Attacker

Kali Linux

192.168.100.10

Estação de segurança ofensiva

Target

Windows 11

192.168.100.20

Máquina-alvo

A infraestrutura utiliza uma rede privada e isolada, sem interação com sistemas de terceiros.

Ferramentas e tecnologias

Kali Linux

Windows 11

Metasploit Framework

MSFvenom

Git

GitHub

Arquitetura

A arquitetura é composta por duas máquinas virtuais conectadas à mesma rede isolada.

Kali Linux (192.168.100.10) — Rede isolada — Windows 11 (192.168.100.20)

