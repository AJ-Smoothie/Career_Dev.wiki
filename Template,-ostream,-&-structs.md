Beans baby!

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
  
  Monster<std::string> m {Monster<std::string>::MonsterType::orc, "Charlie the Great!", "sickly"};

  Monster<int> n;

  n.monster = Monster<int>::MonsterType::giant_spider;
  n.name = "Blackwater (British accent)";
  n.health = 455;

  cout << m << n;

  return 0;
} 

```