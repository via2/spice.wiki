https://scalesec.com/blog/identify-unused-service-accounts-in-gcp/

https://qiita.com/hnw/items/1e8ba8b6f64214205d89
https://qiita.com/nii_yan/items/fc571d9ed3cac76aabb8
https://gitlab.com/gitlab-com/gl-security/security-operations/gl-redteam/gcp_misc/-/tree/master

SDK使いたい場合これ
#gcloud auth application-default login

https://qiita.com/fetaro/items/f44d47191fff9f7b10e4

単純にログインする場合は、gcloud auth　login

シェルスクリプト

①まずProjectIDをセット
gcloud config set project PROJECT_ID

②gcloud services enable recommender.googleapis.com を有効にする
```
#! /bin/bash

for id in `gcloud projects list --format="value(projectId.scope())"`
do
  echo "Enabling Recommender on project ID: $id"
  gcloud services enable recommender.googleapis.com --project=$id
done

か
PROJECTS=$(gcloud projects list --format="value(projectId.scope())")

for id in $PROJECTS
do
  echo "Enabling Recommender on project ID: $id"
  gcloud services enable recommender.googleapis.com --project=$id
done

```

gcloud recommender insights list \
	--insight-type=google.iam.serviceAccount.Insight \
	--location=global \
	--filter=SERVICE_ACCOUNT_USAGE \
	--format=json

gcloud recommender insights list --insight-type=google.iam.serviceAccount.Insight --location=global --filter=SERVICE_ACCOUNT_USAGE --format=json --project="cogent-altar-328813"

#指定したサービスアカウントのIAM権限確認
gcloud beta asset search-all-iam-policies --scope='projects/cogent-altar-328813'  --query='policy : "serviceAccount:メアド"'


#GIPが使われていないものをピックアップ 
gcloud recommender recommendations list \
    --project=プロジェクト名 \
    --location=global \
    --recommender=google.compute.address.IdleResourceRecommender \
    --format=yaml