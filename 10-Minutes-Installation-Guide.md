<em>Page needs to be rewritten</em>

# Required software

* Install git
* Install ruby (Ver. 2.0.0)
* Install <tt>ruby devkit</tt>
* Install required gems: <tt>gem install  rake watir-webdriver pry json rest-client nokogiri --no-ri --no-rdoc</tt>
  * rspec 3.x is latest supported version: <tt>gem install rspec --no-ri --no-rdoc</tt>
* Checkout your working copy: <tt>git clone https://github.com/ckaiser79/webtest-rb.git</tt>
* Configure your working copy
  * download latest chromedriver.exe and iedriver.exe, see links below
  * place chromedriver.exe and iedriver.exe in your path
  * copy <tt>machine-specific.yml.sample</tt> to <tt>machine-specific.yml</tt> and adjust it.
* Run sample testcases to see if it works, then review it: 

   webtest-rb/bin> ruby webtest-rb -c -f -r
   webtest-rb/bin> ruby webtest-rb -p


## Install Ruby and required gems 

On windows install ruby, e.g. using http://rubyinstaller.org/. Version 2.0.0 on Windows x64 ist tested best.

## Install & configure ruby devkit

* Install ruby devkit from http://rubyinstaller.org/add-ons/devkit/. 
* Be sure you use the correct version for your architecture.

Unzip the directory, then change in the directory and execute:

  ruby dk.rb init 
  ruby dk.rb install

## Supported plugin versions

Single plugins:

| GEM |VERSION|REMARK|
|:----|-------|:-----|
| rake | 0.9.2.2 | |
| rspec | 2.14.0 | latest supported version |
| pry | 0.9.9.6  | optional interactive shell for debugging |

For browser based tests:

|| GEM || VERSION || REMARK || 
|| watir-webdriver || 0.6.4 || ||

For rest client support

<table>
<thead>
<tr>
  <th>GEM</th>
  <th>VERSION</th>
  <th>REMARK</th>
</tr>
</thead>
<tbody>
<tr>
  <td>json</td>
  <td>0.6.4</td>
  <td>json parser</td>
</tr>
<tr>
  <td>rest-client</td>
  <td>1.6.7</td>
  <td>like curl</td>
</tr>
<tr>
  <td>nokogiri</td>
  <td>1.6.3.1</td>
  <td>xml parser</td>
</tr>
</tbody>
</table>

## Remarks 

During the installation of {{{pry}}} an error might occure:

  Installing RDoc documentation for pry-0.9.12...

  RDoc::Parser::Ruby failure around line 25 of
  lib/pry/commands/ls.rb

Before reporting this, could you check that the file you're documenting
has proper syntax:

  /usr/bin/ruby1.9.1 -c lib/pry/commands/ls.rb

  RDoc is not a full Ruby parser and will fail when fed invalid ruby programs.

  The internal error was:

        (NoMethodError) undefined method `name' for #<RDoc::RubyToken::TkDOT:0x00000002763e58>

  ERROR:  While generating documentation for pry-0.9.12
  ... MESSAGE:   undefined method `name' for #<RDoc::RubyToken::TkDOT:0x00000002763e58>
  ... RDOC args: --op /var/lib/gems/1.9.1/doc/pry-0.9.12/rdoc lib --title pry-0.9.12 Documentation --quiet
  christian@saturn:~/developing/svnwork/webtest-rb/spec$ sudo gem install pry --no-ri --no-rdoc


To to avoid this, do not install rdoc for pry:

<tt>gem install pry --no-ri --no-rdoc</tt>

# Checkout your working copy 

Get it from the sources using this command:

  git clone https://github.com/ckaiser79/webtest-rb.git

# Configure your working copy =

  # create default directories and files
  webtest-rb> rake install

  # set apphome to absolute webtest-rb path
  webtest-rb/conf> edit machine-specific.yml 

  # test installation
  webtest-rb/bin> ruby webtest-rb -c -r

