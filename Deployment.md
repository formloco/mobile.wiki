# <u>Angular Frontend</u>

The fastest way to get up and running is to copy the `/dist/forms` folder into a web server directory. formloco will run when you hit the web URL in your browser. In this scenario, data will be hosted by formloco.

A typical frontend deployment would run from a subdomain. `ie. form369.formloco.com`

If you would like to run formloco as your own check out the `Rebranding` section in the SDK:

https://github.com/formloco/form369/wiki/SDK

If you are running your own micro services, you must update the Angular production environment file, recompile using `ng build --prod` and then copy your new build to your web server.

Here is the formloco environment file for reference:
```
export const environment = {
  production: true,
  authUrl:      'https://bluerockmicro.com/auth/',
  userUrl:      'https://bluerockmicro.com/user/',
  apiUrl:       'https://bluerockmicro.com/api/',
  formUrl:      'https://bluerockmicro.com/form/',
  fileUrl:      'https://bluerockmicro.com/file/',
  emailUrl:     'https://bluerockmicro.com/email/',
  connectorUrl: 'https://bluerockmicro.com/connector/',
  swaggerUrl:   'https://bluerockmicro.com/api/docs/',
  staticUrl:    'https://bluerockmicro.com/static/',
  linkUrl:      'https://form369.formloco.com/',
  templateUrl:  'https://bluerockmicro.com/template/',
  
  
  redirectForgotPasswordUrl:  'https://form369.formloco.com/#########################################',
  pinKeySecret: '#########'

}

NodeJS Micro Services
Once you have the frontend running you will need to deploy the micro services and then update the Angular frontend to point to your micro services server. The server consists of two main parts.

NodeJS Micro Services
NGINX Reverse Proxy
There are nine NodeJS micro services, for more information on each of them checkout https://github.com/formloco/form369/wiki/micro-services

formloco uses PM2 to manage the micro services.

To install and configure the micro services follow these steps.

git clone https://github.com/formloco/micro-services.git
run npm install
install PM2 and start each micro service in their respective directory.
Here is a screenshot of the nine micro services running.



Here is an example of a NGINX Reverse Proxy configuration file.

##
# You should look at the following URL's in order to grasp a solid understanding
# of Nginx configuration files in order to fully unleash the power of Nginx.
# https://www.nginx.com/resources/wiki/start/
# https://www.nginx.com/resources/wiki/start/topics/tutorials/config_pitfalls/
# https://wiki.debian.org/Nginx/DirectoryStructure
#
# In most cases, administrators will remove this file from sites-enabled/ and
# leave it as a reference inside of sites-available where it will continue to be
# updated by the nginx packaging team.
#
# This file will automatically load configuration files provided by other
# applications, such as Drupal or Wordpress. These applications will be made
# available underneath a path with that package name, such as /drupal8.
#
# Please see /usr/share/doc/nginx-doc/examples/ for more detailed examples.
##

# Default server configuration
#
server {

	# SSL configuration
	#
	# listen 443 ssl default_server;
	# listen [::]:443 ssl default_server;
	#
	# Note: You should disable gzip for SSL traffic.
	# See: https://bugs.debian.org/773332
	#
	# Read up on ssl_ciphers to ensure a secure configuration.

	# add_header 'Access-Control-Allow-Origin' '*' always;
        # add_header 'Access-Control-Allow-Credentials' 'true';
        # add_header 'Access-Control-Allow-Headers' 'Authorization,Accept,Origin,DNT,X-CustomHeader,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Content-Range,Range';
        # add_header 'Access-Control-Allow-Methods' 'GET,POST,OPTIONS,PUT,DELETE,PATCH';

	location /auth/ {
		proxy_pass http://localhost:9000/;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
	}

	location /auth/token {
                proxy_pass http://localhost:9000/token;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
        }

	location /user/ {
                proxy_pass http://localhost:9001/;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
        }        

	location /form/ {
                proxy_pass http://localhost:9002/;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;               
	        proxy_cache_bypass $http_upgrade;
        }

	location /template/ {
                proxy_pass http://localhost:9002/template/;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
        }

	location /api/ {
               proxy_pass http://localhost:9003/;
               proxy_http_version 1.1;
               proxy_set_header Upgrade $http_upgrade;
               proxy_set_header Connection 'upgrade';
               proxy_set_header Host $host;
               proxy_cache_bypass $http_upgrade;
        }

	location /email/ {
                proxy_pass http://localhost:9004/;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
        }

        location ~ ^/connector/(.*) {
                proxy_pass http://localhost:9005;
		proxy_redirect off;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_cache_bypass $http_upgrade;
        }

	location /file/ {
                proxy_pass http://localhost:9006;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
        }

	location ~ ^/api/docs/(.*) {
		proxy_pass http://localhost:3690;
		proxy_redirect off;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_cache_bypass $http_upgrade;
        }

	location /static/ {
                proxy_pass http://localhost:8080;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
        }

	root /var/www/html;

}


# Virtual Host configuration for example.com
#
# You can move that to a different file under sites-available/ and symlink that
# to sites-enabled/ to enable it.
#
#server {
#	listen 80;
#	listen [::]:80;
#
#	server_name example.com;
#
#	root /var/www/example.com;
#	index index.html;
#
#	location / {
#		try_files $uri $uri/ =404;
#	}
#}

}

PostgeSQL Database
formloco is a multi-tenant application. The Owner database is responsible for users, tenants, templates and shares.

Each registered user received a Tenant database that is created upon signup so there is no need to setup any other data structures other than the Owner database.

Here is the SQL creation script you need to run.

CREATE SEQUENCE IF NOT EXISTS user_id_seq;

-- Table Definition
CREATE TABLE "public"."user" (
    "id" int4 NOT NULL DEFAULT nextval('user_id_seq'::regclass),
    "tenant_id" uuid,
    "role" varchar,
    "first_name" varchar,
    "last_name" varchar,
    "password" varchar,
    "email" varchar,
    "status" varchar,
    "members" jsonb,
    "settings" jsonb,
    "last_token" varchar,
    "date_created" timestamp DEFAULT now(),
    "date_archived" timestamp,
    "user_created" jsonb,
    "user_archived" jsonb,
    "handle" varchar,
    "date_expirey" timestamp,
    PRIMARY KEY ("id")
);

CREATE SEQUENCE IF NOT EXISTS tenant_id_seq;

-- Table Definition
CREATE TABLE "public"."tenant" (
    "id" int4 NOT NULL DEFAULT nextval('tenant_id_seq'::regclass),
    "tenant_id" uuid NOT NULL,
    "company_logo" varchar,
    "company_name" varchar,
    "first_name" varchar,
    "last_name" varchar,
    "email" varchar,
    "address_street" varchar,
    "address_city" varchar,
    "address_prov_state" varchar,
    "address_country" varchar,
    "address_postal_zip" varchar,
    "date_created" timestamp DEFAULT now(),
    "date_archived" timestamp,
    "date_last_access" timestamp,
    "user_created" jsonb,
    "user_archive" jsonb,
    "handle" varchar,
    PRIMARY KEY ("id")
);

CREATE SEQUENCE IF NOT EXISTS template_id_seq;

-- Table Definition
CREATE TABLE "public"."templates" (
    "id" int4 NOT NULL DEFAULT nextval('template_id_seq'::regclass),
    "form" jsonb,
    "description" text,
    "date_created" timestamp DEFAULT now(),
    "date_archived" timestamp,
    "user_created" jsonb,
    "user_updated" jsonb,
    "is_published" bool,
    "user_archived" jsonb,
    PRIMARY KEY ("id")
);

CREATE SEQUENCE IF NOT EXISTS share_id_seq;

-- Table Definition
CREATE TABLE "public"."share" (
    "id" int4 NOT NULL DEFAULT nextval('share_id_seq'::regclass),
    "tenant_id" uuid,
    "forms" jsonb,
    "status" varchar,
    "email" varchar,
    "role" varchar,
    "is_tenant_share" bool,
    "date_created" timestamp DEFAULT now(),
    "user_created" jsonb,
    PRIMARY KEY ("id")
);
```

# <u>Node Environment</u>

Setting environment `export NODE_ENV=prod`

Checking node environment `printenv`