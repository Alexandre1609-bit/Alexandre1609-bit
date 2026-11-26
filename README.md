# Alexandre Régnier

Étudiant en première année de BUT Informatique, après une licence de japonais.
Je monte un cluster Kubernetes chez moi, je le casse souvent, et je note tout ce que j'apprends en le réparant.

[LinkedIn](https://www.linkedin.com/in/alexandre-regnier2/)

---

## Ce qui m'intéresse

- La sécurité : shift-left, sécurité runtime, supply chain
- L'infra : Linux, réseau, automatisation avec Ansible et Terraform
- Le cloud-native : Kubernetes, GitOps, observabilité

Avant l'informatique, j'ai fait une licence LLCER japonais (JLPT N2). Au fond, c'est le même exercice : au début on ne comprend rien, et on avance par petites victoires.

---

## Himmel, mon homelab

Un cluster Kubernetes bare-metal sur 3 Lenovo M720q. Tout passe par Git : Terraform et Ansible pour les machines, ArgoCD pour le reste. Je le fais évoluer vers des pratiques de production, avec des scans en CI et des audits de sécurité réguliers dont je corrige les points un par un.

Stack : Terraform, Ansible, ArgoCD, Cilium, Prometheus, Grafana, Loki, Falco, Kyverno, Trivy, Gitleaks, Semgrep.

J'ai pris Cilium pour avoir le réseau, les Network Policies et l'observabilité (Hubble) dans un seul outil plutôt que trois. Hubble m'a d'ailleurs servi à comprendre pourquoi mes premières policies ne filtraient pas ce que je croyais : derrière la Gateway, nginx ne voit jamais l'IP du client, seulement l'Envoy de la Gateway.

Une vingtaine de devlogs racontent les choix, les erreurs et les corrections : [les devlogs](https://github.com/Alexandre1609-bit/Projet-Himmel/tree/main/docs).
Un exemple de démarche complète, du test raté à la policy validée : [CiliumNetworkPolicy pour nginx](https://github.com/Alexandre1609-bit/Projet-Himmel/issues/21).

En ce moment, je corrige les failles relevées par mon premier audit réalisé avec l'IA : Network Policies, Pod Security, durcissement des nœuds et de la CI.

---

## Certifications

- CCNA 200-301 (2026)
- LPI Linux Essentials (2025)
- TryHackMe Pre-Security et Cyber Security 101 (2025)

Prochaines : CKA et Terraform Associate, puis une certif cloud (AWS ou GCP).

---

## À côté

Piano, lecture, course à pieds et le Japon.
