# How not to use Terraform

## or is it?

HashiCorp Terraform is a tool for reliably deploying infrastructure. Pretty much anything with an API can be used with a vast array of first and third-party providers (plug-ins for different types of resources). The Terraform code written in HCL (HashiCorp Configuration Language) specifies what you want in a declarative manner, and Terraform the program evaluates the code and determines what needs to be performed to achieve the desired state.

So, what shouldn’t you be doing with it? Firstly, the code is intended to be able to be run multiple times without breaking (idempotent). It should be able to be run by different teams and have a reliable outcome. This means it shouldn’t have any local dependencies that could affect the outcome of the run. Don’t depend on a specific version of tools, and don’t change anything on the local environment - unless that’s what you wanted to do.

## Terraform as a local provisioner

Sometimes you need to change things on the local environment. Specifically, you are making changes because you are installing software on a system and the best tool for orchestrating that is HashiCorp Packer. Packer lets you create a new instance (AWS, GCP or otherwise) and remotely install software on it, then snapshot the resulting changes. Then use that as the basis for a fleet of immutable machines.

You want to take a machine from a base state (that could have a few unknowns) and apply a reliable set of changes using a declarative set of instructions to get a known output. In this case use Terraform and some HCL code to create templated files, run some commands to change the local machine state. You can even use terraform modules as a source of reusable code that Terraform can fetch from a central store and apply version-controlled changes.

## Using Packer to run Terraform

Straight out of the box Packer can upload files, run different script types and even install Configuration management tools like Chef, Puppet and Salt-Stack. The task here would be to upload some HCL code files (with the required .TF extension), download and install Terraform and then run it. The code snippet below shows just that.

```hcl
"provisioners": [
  {
    "destination": "/tmp/packer/",
    "source": "./tfcode",
    "type": "file"
  },
  {
    "inline": [
      "sudo yum install -y unzip curl",
      "curl https://releases.hashicorp.com/terraform/0.12.12/terraform_0.12.12_linux_amd64.zip -o /tmp/packer/terraform.zip",
      "sudo unzip -d /usr/local/bin/ /tmp/packer/terraform.zip",
      "cd /tmp/packer && sudo /usr/local/bin/terraform init",
      "cd /tmp/packer && sudo /usr/local/bin/terraform apply -auto-approve"
    ],
    "type": "shell"
  }
]
```
The result was quite successful. I worked with running the code inside a Docker container to quickly refine the templates and verify the output. Then once it was fairly complete I would spin up an instance in my cloud of choice and was building images in no time.
Next, I was inspired by a talk from HashiConf ’19 by Megan Marsh, “[Extending Packer](https://www.hashicorp.com/resources/extending-packer)” and thought “maybe I’ll just try to make this even better, I’ll make a Packer provisioner do this for me!”

## A Packer Provisioner using Terraform

Having proven that it wasn’t such a crazy idea to use Terraform this way I set about a crash course in Golang programming and tried to create the packer-provisioner-terraform. It needs to upload the code files, install Terraform and let you specify Terraform variables. The Packer source code was available to look at as a reference while I was building it. Next, the config would be as simple as a few lines to tell Packer where to upload the files from and let it run. (a couple of caveats are you need to install the plugin into your ~/.packer/plugins directory and it defaults to using cURL to download the Terraform Zip.).
```hcl
"provisioners": [
  {
    "type": "terraform",
    "version": "0.12.14",
    "code_path": "./tfcode"
  }
]
```
## Why not use Terraform like this?
Well, for a start you would be limited to the resources available by the local and null providers. Possibly this use-case will encourage an expansion of the capabilities of those providers. There is a library with a CLI called Go-getter also made by HashiCorp that can be used to great effect and is already incorporated into Terraform that could allow the local_file resource to download and extract files. Also, a local_directory resource and support for users and groups for file permissions would help a lot too.
Aside from the limitations, it is working fairly well in its infant state.