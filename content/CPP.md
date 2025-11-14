---
tags:
  - cpp
---
##### How to improve the performance of input/output operations

By adding the following snippet into top of cpp file:

```cpp
static auto _ = [](){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	return nullptr;
}();
```

[using size_t](https://en.cppreference.com/w/c/types/size_t#:~:text=size_t%20is%20commonly%20used%20for,on%2032%2Dbit%20modular%20arithmetic.)
`size_t` can store the maximum size of a theoretically possible object of any type (including array).