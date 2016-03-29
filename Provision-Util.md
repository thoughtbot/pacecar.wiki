## Provision Util

1. Make sure the new util is assigned the util elastic ip

2. `ansible-playbook provision/playbook.yml -i provision/inventory -u ubuntu --skip-tags='dev' -l util --extra-vars 'user=ubuntu'`