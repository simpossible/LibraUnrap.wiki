## Rust

---
#### self | Self
 `ChildNumber` 中有一句 `*self = Self(self.0 + other.0` 的用法出自下面的代码

```
impl ChildNumber {
    /// Constructor from u64
    pub fn new(child_number: u64) -> Self {
        Self(child_number)
    }

    /// Bump the ChildNumber
    pub fn increment(&mut self) {
        self.add_assign(Self(1));
    }
}

impl std::ops::AddAssign for ChildNumber {
    fn add_assign(&mut self, other: Self) {
        *self = Self(self.0 + other.0)
    }
}

impl std::convert::AsRef<u64> for ChildNumber {
    fn as_ref(&self) -> &u64 {
        &self.0
    }
}

impl std::convert::AsMut<u64> for ChildNumber {
    fn as_mut(&mut self) -> &mut u64 {
        &mut self.0
    }
}
```

self 与 c++ 的 this，OC 的 self 一个意思。 Self 与 OC 的 类方法中的 self 等价。

这里就有一个疑惑了？这个不就是保存一个uint的值吗？为什么是替换了self指向的整个空间。
---