# Module Overview

Each Red Barron module configures a defined resource and abstracts most of the code necessary to configure the underlying Terraform [provider](https://www.terraform.io/docs/providers/index.html).

Let's take a look at an extremely simple example (this was taken from the [basic_http_c2_linode.tf](../blob/master/examples/basic_http_c2_linode.tf) example config file):

```hcl
module "http_c2" {
  source = "./modules/linode/http-c2"
}

module "http_rdir" {
  source = "./modules/linode/http-rdir"

  redirect_to = "${module.http_c2.ips}"
}
```

1. We define the `http_c2` module and give it the source which in this case is the folder located at `./modules/linode/http-c2`. As the name entails, this module will create a HTTP C2 server in Linode. If you take a look at the [linode/http-c2](../blob/master/modules/linode/http-c2/README.md) module documentation you will see that it doesn't have any required arguments so we don't really need to specify anything else.

2. We now want an HTTP redirector in order to obfuscate our C2 server. We define the `http_rdir` module and give it the appropriate module source location. Looking at the [linode/http-rdir](../blob/master/modules/linode/http-rdir/README.md) module docs we see the only required argument is a list of IPs to redirect HTTP traffic to. Luckily the output of the `http_c2` module gives us exactly that! All we now need to do is feed the output of the `http_c2` module to the `required_to` argument. This also creates an [implicit dependency](https://www.terraform.io/intro/getting-started/dependencies.html#implicit-and-explicit-dependencies) meaning that Terraform will first create the HTTP C2 *before* the HTTP redirector since we need it's IP.

All modules generate unique SSH keys for each instance and are outputted to the `./ssh_keys` directory once the resource has been successfully created.

You're now ready to create your Red Team infrastructure! Once you've [set the environment variables with the appropriate API keys](Installation) (in our example you'd only need the Linode API key), save the above example to the root folder of the repository and run the following:

* `terraform init` ([Documentation](https://www.terraform.io/docs/commands/init.html))
* `terraform plan` ([Documentation](https://www.terraform.io/docs/commands/plan.html))

Finally let's create our infrastructure and watch all the magic happen automatically:
* `terraform apply` ([Documentation](https://www.terraform.io/docs/commands/apply.html))

