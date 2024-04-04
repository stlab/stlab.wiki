Implementation of a defer macro for library consideration.

```cpp
#include <iostream>
#include <utility>

using namespace std;

struct annotate {
    annotate() { cout << "annotate ctor\n"; }
    annotate(const annotate&) { cout << "annotate copy-ctor\n"; }
    annotate(annotate&&) noexcept { cout << "annotate move-ctor\n"; }
    annotate& operator=(const annotate&) { cout << "annotate copy-assign\n"; return *this; }
    annotate& operator=(annotate&&) noexcept { cout << "annotate move-assign\n"; return *this; }
    ~annotate() { cout << "annotate dtor\n"; }
    friend inline void swap(annotate&, annotate&) { cout << "annotate swap\n"; }
    friend inline bool operator==(const annotate&, const annotate&) { return true; }
    friend inline bool operator!=(const annotate&, const annotate&) { return false; }
};

annotate g() {
    return annotate{};
}
void f(annotate) { }

template <class F, class Require = std::enable_if_t<std::is_nothrow_invocable_v<F>>>
struct defer {
    F _f;
    defer(F&& f) : _f{std::move(f)} { }
    ~defer() { _f(); }
};

struct no_return{ };

#define STLAB_MACRO_CONCAT_(X, Y) X##Y
#define STLAB_MACRO_CONCAT(X, Y) STLAB_MACRO_CONCAT_(X, Y)
#define STLAB_ESCAPE(...) __VA_ARGS__
#define STLAB_STRIP_PARENS(X) X
#define STLAB_DEFER(F)                                                             \
    defer STLAB_MACRO_CONCAT(stlab_defer_, __LINE__){[&]() noexcept -> no_return { \
        { STLAB_STRIP_PARENS(STLAB_ESCAPE F) }                                     \
        return no_return{};                                                        \
    }};

int main() {
    int i{42};
    STLAB_DEFER((cout << i << "\n";))
    STLAB_DEFER((cout << i << "\n";))
    i = 54;
    cout << "End of function\n";
}
```