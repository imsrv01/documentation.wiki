
gcloud iam service-accounts add-iam-policy-binding imsrv01@my-kubernetes-codelab-227201.iam.gserviceaccount.com --member='user:imsrv01@gmail.com' --role='roles/owner'


gsutil cp gs://artifacts.my-kubernetes-codelab-227201.appspot.com/vagrant_2.2.3_linux_amd64.zip ./