Ruby on Windows can be a bit finicky and needs to coaxing to get it to work.  Follow these instructions and you should be on your way.

Forget Ruby 2.x, the latest and greatest seems unstable on Windows and I recommend the old stable release [Ruby 1.9.x](http://rubyinstaller.org/downloads/) with the appropriate Dev Kit (on the same page as the Ruby download) and [RubyGems](https://rubygems.org/pages/download).  After Ruby has been installed, you must setup the DevKit; run the install package and extract it wherever, then run within that directory:

	ruby dk.rb init
	ruby dk.rb install

Install RubyGems then downgrade it to a previous version for compatibility reasons (don't ask):

	gem update --system 2.0.3
	
Finally, you can install the mock service for pact.  Run the following command to install it globally:

	gem i json pact-mock_service

And you're done. 