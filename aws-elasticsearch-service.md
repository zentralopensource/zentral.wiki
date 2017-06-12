# Use the Elasticsearch service on AWS

The main issue is the control of the access to the ES domain.

[This document](https://aws.amazon.com/blogs/security/how-to-control-access-to-your-amazon-elasticsearch-service-domain/) was the main source of information.

(We will only talk about resource based policies in this document.) 

There are 2 ways to authenticate the requests made to an ES domain. The IP address, or the request signature. It is possible in Zentral to configure the elasticsearch inventory store to use a [Signature Version 4](http://docs.aws.amazon.com/general/latest/gr/signature-version-4.html). But if you want to use Kibana on the Zentral server, or connect to the Kibana instance of the ES domain, you will have to allow the request from the public IP address(es) of the server(s) where nginx or kibana is running (because Kibana can't sign the requests). You can combine the two policies (See "Proxy-based access to Amazon ES from Kibana" in the AWS documentation) to allow signed requests from all the servers and unsigned requests only from the nginx server (what we do in this document). Of course, if you have only one server, it is also possible and easier to only allow unauthenticated requests from its public IP address without having to use signed requests.

## Get the credentials

Get the [ARN](http://docs.aws.amazon.com/general/latest/gr/aws-arns-and-namespaces.html) of the user/group/role that is going to be use to connect to elasticsearch from Zentral. Get an access id and the corresponding secret key.

## Attach the following policy to the ES domain

User ARN follow this form: `arn:aws:iam::3748929384930:user/godzillatest`

Resource ARN follow this form: `arn:aws:es:eu-central-1:3748929384930:domain/godzilla/*`

```json
 {
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "ARN OF THE USER"
      },
      "Action": ["es:ESHttpDelete", "es:ESHttpGet", "es:ESHttpHead", "es:ESHttpPost", "es:ESHttpPut"],
      "Resource": "ARN OF THE ES DOMAIN"
    },
    {
      "Sid": "",
      "Effect": "Allow",
      "Principal": {
        "AWS": "*"
      },
      "Action": ["es:ESHttpDelete", "es:ESHttpGet", "es:ESHttpHead", "es:ESHttpPost", "es:ESHttpPut"],
      "Resource": "ARN OF THE ES DOMAIN",
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": "PUBLIC IP ADDRESS OF THE ZENTRAL SERVER RUNNING NGINX"
        }
      }
    }
  ]
}
```

You can do that when you create the domain, or at anytime afterwards. It may take a couple of minutes for the new policy to be applied, so be patient and look the the status in the configuration page.

## Configure NGINX as a proxy for the ES domain kibana service

In the zentral config for nginx, modify the `/kibana/` location.

`proxy_pass` URL follow this form: `https://search-zentral42-tcent3hij5z5kh384jsu38sj2m3.eu-central-1.es.amazonaws.com`;

```
location /_plugin/kibana {
        auth_request    /admin/users/nginx/auth_request/;
        error_page      401 /401$request_uri;
        proxy_pass      https://FQDN of the kibana service. NO PATH!!;
}
```

You can see that Zentral still guards the access to kibana. We use the technique (`auth_request`) suggested in the Amazon docs.

You will need to reload nginx.

## Configure Zentral to use to the ES service

You need to edit `base.json`.

### the elasticsearch store:

Add the `aws_auth` section. Edit the hosts. Change the `kibana_base_url`.

```json
"elasticsearch": {
      "frontend": true,
      "backend": "zentral.core.stores.backends.elasticsearch",
      "hosts": [
        "https://FQDN of the search endpoint"
      ],
      "aws_auth": {
        "access_id": "ACCESS_ID",
        "secret_key": "SECRET_KEY",
        "region": "ES DOMAIN REGION"
      },
      "index": "zentral-events",
      "kibana_base_url": "/_plugin/kibana/"
}
```

### the extra link to kibana

```json
"extra_links": [
    {
      "url": "/prometheus/",
      "anchor_text": "Prometheus"
    },
    {
      "url": "/_plugin/kibana/",
      "anchor_text": "Kibana"
    }
  ]
```

You need to reload or restart the different Zentral components (use reload_restart.sh if it is available.)
