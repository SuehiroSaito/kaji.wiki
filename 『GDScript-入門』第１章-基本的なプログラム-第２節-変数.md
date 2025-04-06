Label ノードが画面に表示されているという前提

```
extends Label

#列挙型用意  
enum UnitType { UNIT_NEUTRAL, UNIT_ENEMY, UNIT_ALLY }  
enum Named { THING_1, THING_2, ANOTHER_THING = -1 }  

func _ready() -> void:
	# ラベルノードを取得
	var a = [1,2,3]
	self.text = str(typeof(a[1]))
	self.text += "。"

	# Member variables.
	a = 5
	var s = "Hello"
	var arr = [1, 2, 3]
	var dict = {"key": "value", 2: 3}
	var other_dict = {key = "value", other_key = 2}
	var typed_var: int
	var inferred_type := "String"

	# Constants.
	const ANSWER = 42
	const THE_NAME = "Charly"

	# Enums.
	#enum {UNIT_NEUTRAL, UNIT_ENEMY, UNIT_ALLY}
	#enum Named {THING_1, THING_2, ANOTHER_THING = -1}

	var unit = UnitType.UNIT_ENEMY
	var thing = Named.THING_2
	#print(unit)
	self.text += "列挙型 " + str(unit) +"\n"
	self.text += "列挙型 " + str(thing)+"\n"

	# Built-in vector types.
	var v2 = Vector2(1, 2)
	var v3 = Vector3(1, 2, 3)

```