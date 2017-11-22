# Module Overview

Each Red Barron module configures a defined resource and abstracts most of the code necessary to configure the underlying Terraform [provider](https://www.terraform.io/docs/providers/index.html).

Let's take a look at an extremely simple example (this was taken from the [basic_http_c2_linode.tf](../blob/master/examples/basic_http_c2_linode.tf) example config file):

```

module "http_c2" {
  source = "./modules/linode/http-c2"
}

module "http_rdir" {
  source = "./modules/linode/http-rdir"

  // 1 redirector ha. ha. ha... 2 redirectors ha. ha. ha... 3 redirectors ha. ha. ha..
  //count = 4
  redirect_to = "${module.http_c2.ips}"

  //regions = ["TX", "SG"]
}

```