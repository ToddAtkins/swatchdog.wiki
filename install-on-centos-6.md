It's easy to install on centos 6 and just follow below steps:
1. yum install gcc-c++ git perl-CPAN perl-YAML
2. perl -MCPAN -e shell
   shell > install Date::Calc
   shell > install Date::Parse
   shell > install File::Tail
   shell > install Time::HiRes
3. perl Makefile.pl
   make 
   make test