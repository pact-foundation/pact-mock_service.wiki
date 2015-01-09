Integrating the pact-mock-service with grunt is pretty simple, just a few steps to get it working. 

##Dependencies##
You will need to install:
  
    npm install grunt-shell-spawn --save-dev
  
Make sure grunt-shell-spawn is version 0.3.1 +, earlier versions will not work with Windows 32.
  
    npm install grunt-wait --save-dev  
    npm install grunt-mkdir --save-dev
  
##Gruntfile.js##
Make sure to add the load tasks for the dependencies:
  
    grunt.loadNpmTasks('grunt-shell-spawn');
    grunt.loadNpmTasks('grunt-wait');
    grunt.loadNpmTasks('grunt-mkdir');
  
###Grunt taskConfig###

####Shell task for the pact-mock-service command: ####

    shell: {
      options: {
          stdout: true,
          stderr: true,
          failOnError: true
      },
      pact: {
        command: 'pact-mock-service -p 9700', 
        options: {
          async: true
        }
      }
    },

Make sure to specify the port you are using with the pact-mock-service, otherwise it will revert to the default port.
  
The async option will allow the pact service to spin up alongside the rest of the grunt script. 
  
####Wait: ####
  
    wait: {
      options: {
        delay: 1000
      },
      pact: {
      }
    },
  
####Pact .tmp directory: ####
  
    mkdir: {
        tmp: {
	    options: {
		create: ['.tmp/chrome', '.tmp/pacts']
            }
        }
    },

Pact will require its own directory within the .tmp file (and so will chrome).

It's also worth adding the .tmp directory to the clean of your project as well:
  
    clean: [
      '<%= build_dir %>',
      '<%= release_dir %>',
      '<%= package_dir %>',
      '<%= mkdir.tmp.options.create %>' /*.tmp cleanup */
    ],

####Adding the pact-mock-service tasks to your grunt task####
  
    grunt.registerTask('test:e2e', ['connect:test', 'shell:pact', 'wait:pact', 'protractor', 'shell:pact:kill']);
  
In this example: connect:test will be run, spinning up a light web server to run the e2e tests on. 

Grunt will then spin up the pact service and wait for a second to get that setup. 

Then protractor will run, conducting its e2e testing. 

Finally, the pact-mock-service will be killed.
  
###Notes: ###
To make sure pact is terminated properly, adding the option:

    keepAlive: true
  
To the protractor options will make sure shell:pact:kill is run even if the protractor tasks fail. 