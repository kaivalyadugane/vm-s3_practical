icacls final_vm.pem /inheritance:r
icacls final_vm.pem /grant:r "$($env:USERNAME):(R)"

ssh -i vm_key.pem ec2-user@13.60.54.252
scp -i vm_key.pem vm_key.pem ubuntu@13.60.54.252:/home/ubuntu/



{
  "Version":"2012-10-17",
  "Statement":[
    {
      "Sid":"PublicReadGetObject",
      "Effect":"Allow",
      "Principal":"*",
      "Action":"s3:GetObject",
      "Resource":"arn:aws:s3:::my-static-website-12345/*"
    }
  ]
}
