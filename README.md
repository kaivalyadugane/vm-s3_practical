icacls final_vm.pem /inheritance:r
icacls final_vm.pem /grant:r "$($env:USERNAME):(R)"

ssh -i vm_key.pem ec2-user@13.60.54.252
scp -i vm_key.pem vm_key.pem ubuntu@13.60.54.252:/home/ubuntu/
