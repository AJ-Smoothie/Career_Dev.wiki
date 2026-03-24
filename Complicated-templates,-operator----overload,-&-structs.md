You're welcome future you!

```cpp

#include <iostream>
#include "random.h"
#include <utility>  // for std::pair
#include <string>
#include <optional>
#include <vector>

using std::cout;
using std::endl;
using std::cin;

template <typename randomType>
struct Monster
{
  // Define our different monster types as an enum
	enum class MonsterType
    {
      ogre,
      dragon,
      orc,
      giant_spider,
      slime,
    };

  std::string_view enumToStr(MonsterType mt)
    {
      switch(mt)
        {
          case MonsterType::ogre:           return "Ogre";
          case MonsterType::dragon:         return "Dragon";
          case MonsterType::orc:            return "Orc";
          case MonsterType::giant_spider:   return "Giant Spider";
          case MonsterType::slime:          return "slime";
        }
      return "unknown";
    }

  MonsterType monster{}; // empty monster type
  std::string name{};
  randomType health {};
};


// We also need to tell our operator overload here that we are using a template. So let's provide 
// it with the full type as well, which is Monster<type here>
template <typename randomType>
std::ostream& operator<<(std::ostream& out, Monster<randomType>& monster)
{
  out << "\n\nYou selected a "
  << monster.enumToStr(monster.monster)
  << "! Your monster's name is " 
  << monster.name 
  << " and he has a health of " 
  << monster.health << endl << endl << endl;
  return out;
}


int main()
{
  // Remember, you need to use the full type. Since struct monster is a template, you must provide the full type.
  // We even need to do that when we are accessing the enum. So that's Monster<type here>
  Monster<std::string> m {Monster<std::string>::MonsterType::orc, "Charlie the Great!", "sickly"};

  Monster<int> n;

  // Remember to use that full type yo!
  n.monster = Monster<int>::MonsterType::giant_spider;
  n.name = "Blackwater (British accent)";
  n.health = 455;

  cout << m << n;

  return 0;
} 

```