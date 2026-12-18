# cluster_aramis

Rol de Ansible que despliega el clúster del *Ejercicio: LDAP, NFS y Slurm* sobre cuatro Ubuntu Server limpias:

| Máquina | Papel |
|---|---|
| compute-0-0 (172.16.0.10) | servidor LDAP (`dc=ldap,dc=aramis,dc=local`) y cliente, servidor NFS de `/home` y `/export/apps`, `slurmctld` |
| compute-0-1..3 | clientes LDAP, `autofs` para los home, `slurmd` |

- **LDAP**: OUs `usuarios` y `grupos`, grupos A, B y C, 30 usuarios `aramis_XX` (contraseña en `usuarios_password`).
- **NFS y autofs**: cada usuario tiene su home en compute-0-0 con clave SSH propia, así entra en los nodos sin contraseña.
- **Slurm**: colas `panart` (compute-0-1) y `benitez` (compute-0-[2-3], por defecto), autenticación con munge.
- **Environment Modules**: módulo `test` con `/export/apps/test/bin/test.x`.

## Uso

En compute-0-0, como root (con SSH sin contraseña a los nodos):

```bash
apt install -y ansible
ansible-galaxy role install aramisprt-tech.cluster_aramis
cd ~/.ansible/roles/aramisprt-tech.cluster_aramis/tests
ansible-playbook -i inventory cluster.yml
```

Las variables (dominio, usuarios, colas...) están en `defaults/main.yml`.

## Licencia

MIT
