# 注意，以下内容为备份zhihu文章，内容已经过期。

# 动因：利用实际问题比较若干潜在可用于科学计算的编程语言的性能
# 用于比较的问题：自适应梯形定积分算法
# 待求积分表达式：
\int_0^\sqrt{8\pi} \sin(x^2)dx

# 编译方法：
> C++: g++ -O3 -std=c++17
> Rust: cargo build --release
> scala: sbt compile

# 先说结论：
1. 运行时间：Rust<C++<<Scala （25.7：27.9：175.7）:
2. 代码行数：Scala<C++<Rust (97:136:174)
3. 编码愉快度：Scala>Rust>>C++

# 运行时间详情：
Rust：
> time cargo run --release
> ...
> cargo run --release 22.72s user 3.07s system 99% cpu 25.792 total

C++:
> time ./a.out
...
./a.out 26.05s user 1.80s system 99% cpu 27.951 total

Scala：

> time sbt run
> ...
> [success] Total time: 168 s, completed Jan 8, 2019 11:42:52 AM
> sbt run 452.16s user 1.77s system 258% cpu 2:55.73 total

# 总体感受：
我投Rust一票，写起来虽然不如Scala流畅，但是对于一门系统语言来说，已经足够好了。

C++走好不送，虽然我使用C++超过十年了，但是写起来真的很累。

至于Scala，写起来很愉快，很可惜，至少就这个问题而言，它的效率完全无法超过C++和Rust，这还是它自动并行化执行的结果

# 补充：
1. Rust代码是我认真写的
2. C++代码写得不是很仔细
3. Scala代码可能写得比较差，因为我学习Scala一共耗时不到100小时。
4. 都写成了template/generic，对于C++和Rust来说，不至于影响速度，为了验证是不是会影响Scala的速度，我也写了一个非泛型版本的，速度差不多，不改变结论。
5. 经 @Liu Yaxiong 指出，将list换成deque可以提高C++版本程序的速度，我测试了一下，确实如此，事实上，在我的机器上，如果用list，运行时间是113s （是deque版本4倍多!!）。我不知道是什么原因（gcc 7.3.0, linux 4.14.90)，难道是list造成了过多的内存碎片？而且list版本的程序运行时会发现前几次速度还比较快，然后速度很快会降低。

# 以下是代码，欢迎修改自行测试。
Rust:
```
use num_traits::float::Float;
use num_traits::float::FloatConst;
use std::collections::linked_list::LinkedList;
use std::fmt::Debug;

struct Interval<T>
where
    T: Float,
{
    x1: T,
    f1: T,
    x2: T,
    f2: T,
    subsum: T,
}

enum RefineResult<T>
where
    T: Float,
{
    NoMorRefine(Interval<T>),
    Refined(Interval<T>, Interval<T>),
}

impl<T> Interval<T>
where
    T: Float,
{
    pub fn try_refine(self, func: &dyn Fn(T) -> T, eps: T) -> RefineResult<T> {
        let one = T::one();
        let two = one + one;
        let xm = (self.x1 + self.x2) / two;
        let fm = func(xm);
        let ss1 = (self.f1 + fm) * (xm - self.x1) / two;
        let ss2 = (fm + self.f2) * (self.x2 - xm) / two;
        if (ss1 + ss2 - self.subsum).abs() <= eps {
            RefineResult::NoMorRefine(self)
        } else {
            RefineResult::Refined(
                Interval {
                    x1: self.x1,
                    f1: self.f1,
                    x2: xm,
                    f2: fm,
                    subsum: ss1,
                },
                Interval {
                    x1: xm,
                    f1: fm,
                    x2: self.x2,
                    f2: self.f2,
                    subsum: ss2,
                },
            )
        }
    }
}


fn refine_iter<T>(
    func: &dyn Fn(T) -> T,
    (not_refined, mut refined_result): (LinkedList<Interval<T>>, LinkedList<Interval<T>>),
    eps: T,
    original_width: T,
) -> (LinkedList<Interval<T>>, LinkedList<Interval<T>>)
where
    T: Float,
{
    let mut updated_not_refined = LinkedList::new();
    for i in not_refined.into_iter() {
        let interval_width = i.x2 - i.x1;
        match i.try_refine(func, eps / original_width * interval_width) {
            RefineResult::NoMorRefine(i1) => refined_result.push_back(i1),
            RefineResult::Refined(i1, i2) => {
                updated_not_refined.push_back(i1);
                updated_not_refined.push_back(i2);
            }
        }
    }
    (updated_not_refined, refined_result)
}

fn refine_until_converged<T>(
    func: &dyn Fn(T) -> T,
    init_list: LinkedList<Interval<T>>,
    eps: T,
) -> LinkedList<Interval<T>>
where
    T: Float,
{
    let original_width = init_list.back().unwrap().x2 - init_list.front().unwrap().x1;
    let mut unrefined_list = init_list;
    let mut refined_result = LinkedList::new();
    loop {
        let refined = refine_iter(func, (unrefined_list, refined_result), eps, original_width);
        unrefined_list = refined.0;
        refined_result = refined.1;
        if unrefined_list.is_empty() {
            break refined_result;
        }
    }
}

fn sum_up<T>(il: LinkedList<Interval<T>>) -> T
    where
        T: Float + Debug,
{
    let mut sorted: Vec<_> = il.into_iter().map(|x| x.subsum).collect();

    (&mut sorted).sort_by(|a, b| {
        if a.abs() < b.abs() {
            std::cmp::Ordering::Less
        } else if a.abs() > b.abs() {
            std::cmp::Ordering::Greater
        } else {
            std::cmp::Ordering::Equal
        }
    });

    sorted.into_iter().fold(T::zero(), |a, b| a + b)
}


pub fn integrate<T>(func: &dyn Fn(T) -> T, eps: T, init_ticks: &[T]) -> T
where
    T: Float + Debug,
{
    let init_list: LinkedList<_> = init_ticks[1..]
        .iter()
        .zip(init_ticks[0..].iter())
        .map(|(&x2, &x1)| {
            let f1 = func(x1);
            let f2 = func(x2);
            let subsum = (f2 + f1) * (x2 - x1) / (T::one() + T::one());
            Interval::<T> {
                x1,
                f1,
                x2,
                f2,
                subsum,
            }
        }).collect();
    sum_up(refine_until_converged(func, init_list, eps))
}

fn main() {
    for _i in 0..100 {
        println!(
            "{}",
            integrate(
                &|x: f64| x.powi(2).sin(),
                1e-10,
                &[0.0, 1.0, 2.0, (8.0 * f64::PI()).sqrt()]
            )
        );
    }
}
```

C++:
```
//adapt_trapezoid.hpp
#ifndef ADAPT_TRAPEZOID
#define ADAPT_TRAPEZOID

#include <fstream>
#include <tuple>
#include <functional>
#include <cmath>
#include <optional>
#include <deque>
#include <utility>
#include <algorithm>
#include <iostream>
template <typename T>
struct Interval{
    T x1;
    T f1;
    T x2;
    T f2;
    T subsum;

    bool operator<(const Interval<T>& rhs)const{
        return std::abs(subsum)<std::abs(rhs.subsum);
    }

    std::optional<std::pair<Interval<T>, Interval<T> > > try_refine(const std::function<T(T)>& func, 
                                                T eps){
        T xm=(x1+x2)/static_cast<T>(2);
        T fm=func(xm);
        T ss1=(f1+fm)*(xm-x1)/static_cast<T>(2);
        T ss2=(fm+f2)*(x2-xm)/static_cast<T>(2);
        if(std::abs(ss1+ss2-subsum)<=eps){
            return std::optional<std::pair<Interval<T>, Interval<T> > >();
        }
        else
        {
            auto i1=Interval{x1, f1, xm, fm, ss1};
            auto i2=Interval{xm, fm, x2, f2, ss2};
            return std::make_optional(std::make_pair(i1, i2));
        }
        
    }
};

template <typename T>
void refine_iter(const std::function<T(T)>& func, T eps, std::deque<Interval<T> >& intervals, 
                std::deque<Interval<T> >& refined,T original_width)
{
    std::deque<Interval<T> > next_intervals;
    while(!intervals.empty()){
        auto i=intervals.front();
        auto interval_width=i.x2-i.x1;
        auto ii=i.try_refine(func, eps/original_width*interval_width);
        if (ii.has_value()){
            Interval<T> i1, i2;
            std::tie(i1, i2)=ii.value();
            next_intervals.push_back(i1);
            next_intervals.push_back(i2);
        }else{
            refined.push_back(i);
        }
        intervals.pop_front();
    }
    intervals.swap(next_intervals);
}

template <typename T>
T sum_up(std::deque<Interval<T> >& refined){
    T result=static_cast<T>(0);
    std::vector<Interval<T>> sorted;
    sorted.reserve(refined.size());
    for(auto& i:refined){
        sorted.push_back(i);
    }
    std::sort(sorted.begin(), sorted.end());
    for(auto& i:sorted){
        result+=i.subsum;
    }
    return result;
}

template <typename T>
std::deque<Interval<T> > refine_until_converged(
    const std::function<T(T)>& func, std::deque<Interval<T> >& init_list, 
    T eps)
{
    auto original_width=init_list.back().x2-init_list.front().x1;
    std::deque<Interval<T> > result;
    while(!init_list.empty()){
        refine_iter(func, eps, init_list, result, original_width);
    }
    return result;
}

template<typename T>
T integrate(const std::function<T(T)>& func, 
            T eps,std::vector<T> init_ticks)
{
    std::deque<Interval<T> > init_list;
    for(size_t i=0;i<init_ticks.size()-1;++i){
        T x1=init_ticks[i];
        T x2=init_ticks[i+1];
        T f1=func(x1);
        T f2=func(x2);
        T subsum=(f1+f2)*(x2-x1)/static_cast<T>(2);
        Interval<T> ii{x1, f1, x2, f2, subsum};
        init_list.push_back(ii);
    }
    auto pp=refine_until_converged(func, init_list, eps);
    
    return sum_up(pp);
}

#endif


//main.cpp:
#include "adapt_trapezoid.hpp"

#include <queue>
#include <iostream>

using namespace std;

constexpr double PI=3.14159265358979323846;

double foo(double x){
    return std::sin(x*x);
}

int main()
{
    std::function<double(double)> foo1(foo);
    for(int i=0;i<100;++i){
    std::cout<<integrate(foo1,1e-10, std::vector<double>{0.0,1., 2., std::sqrt(8.0*PI)})<<std::endl;
    }
}
```

Scala:
```
import spire.math.Fractional;
import spire.syntax.fractional._


import scala.math._

class Interval[T: Fractional : Ordering](val x1: T, val f1: T, val x2: T, val f2: T) {

  val subsum = (f1 + f2) * (x2 - x1) / 2.0;

  def split(func: T => T): (Interval[T], Interval[T]) = {
    /*
    * split an interval into two
    * */
    val xm = (x1 + x2) / (Fractional[T].one+Fractional[T].one);
    val fm = func(xm);
    (new Interval[T](x1, f1, xm, fm), new Interval[T](xm, fm, x2, f2))
  }

  def try_refine(func: T => T, eps: T, full_width: T): Either[(Interval[T], Interval[T]), Interval[T]] = {
    /*
    * if the difference between subsum of current interval and the sum of subsum's of splitted intervals
    * is less than a threshold (i.e., eps), then this interval is done, otherwise the splitted result is returned
    * */
    val width = this.x2 - this.x1;
    val eps1 = eps * width / full_width;
    val (i1, i2) = this.split(func);
    if (Fractional[T].abs(i1.subsum + i2.subsum - this.subsum) > eps1) {
      Left((i1, i2))
    } else {
      Right(this)
    }
  }
}

object Interval {
  final def refine_iter[T: Fractional : Ordering](func: T => T, previous: (List[Interval[T]], List[Interval[T]]), eps: T, full_width: T): (List[Interval[T]], List[Interval[T]]) = {
    /*
    * previous._1 is the list of intervals that has not yet been done
    * previous._2 is the list of intervals that has been done
    * The return value has the same structure
    * */


    var need_more_refine = List[Interval[T]]();
    var refined = previous._2;
    for (i <- previous._1) {
      i.try_refine(func, eps, full_width) match {
        case Left((i1, i2)) => {
          need_more_refine = i1 :: i2 :: need_more_refine
        }
        case Right(i) => {
          refined = i :: refined
        }
      }
    }
    (need_more_refine, refined)
  }

  final def init_interval[T: Fractional : Ordering](func: T => T, init_ticks: List[T]): List[Interval[T]] = {
    for ((x1, x2) <- init_ticks.init.zip(init_ticks.tail)) yield new Interval[T](x1, func(x1), x2, func(x2))
  }

  final def refine_until_converge[T: Fractional : Ordering](func: T => T, init_ticks: List[T], eps: T): T = {
    var intervals = this.init_interval(func, init_ticks);
    val full_width = init_ticks.last - init_ticks.head;
    var refined = List[Interval[T]]();
    while (!intervals.isEmpty) {
      val (i1, ss1) = refine_iter(func, (intervals, refined), eps, full_width);
      intervals = i1;
      refined = ss1;
    }
    var s = 0.0;
    refined.sortBy(x => Fractional[T].abs(x.subsum)).foldLeft(Fractional[T].zero) { (a, b) => a + b.subsum }
  }
}


object Main {
  def main(args: Array[String]): Unit = {
    for (i <- 1 to 100) {
      val xx = Interval.refine_until_converge[Double](x => sin(x * x), List(0.0, 1.0, 2.0, sqrt(8.0 * scala.math.Pi)), 1e-10);
      System.out.println(xx);
    }
  }
}
```
