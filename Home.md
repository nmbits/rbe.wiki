RBe: A Haiku C++ API bindings for Ruby
======================================

Contributor's memo
------------------

If your are interested in making Haiku's classes accessible from ruby scripts, please read this page.

### 1. Create ".def" file
".def" file is a recipe to generate C++ codes which exports specific Haiku's class to Ruby. For example, "Alert.def" describes how to generate "Alert.cpp" and "Alert.hpp", which are implementation of "B::Alert (BAlert in ruby)".

".def" file is required for each Haiku's class.

There is a useful tool ("htodef.rb" in gen/bin) to generates ".def" file from specified Haiku's header file. The following command displays contents of "Alert.def" generated from specified Haiku's header file.

    ruby -I gen/lib gen/bin/htodef.rb /boot/system/develop/headers/os/interface/Alert.h BAlert

### 2. Generate ".cpp" and ".hpp"
Run `rake`. Rakefile detects ".def" files in "defs" directory and generates ".cpp" and ".hpp"

### 3. Update Makefile
Run `ruby extconf.rb`

### 4. Build
Run `make`. Some modifications may be needed to complete building. Please check compiler's errors and consider extra modifications on the following files:
 - convert.h: coversion from native value to CRuby's VALUE.
 - consts.cpp: defines consts.

### 5. Test
Segmentation faults are caused typically in <Class>::rbe__gc_free() function when a object is doubly deleted. To fix this, rbe__gc_free() should be specialized. Please take a look at "MenuItem_c.cpp" or other files.
