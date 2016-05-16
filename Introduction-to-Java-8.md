    ☐ Interfaces
     ☐ default methods
     ☐ static methods in interfaces
     ☐ Anonymous Inner Classes? NO, THANKS
     ☐ FunctionlInterface (@ also)
     ☐ Introduce model Person
     ☐ Lambda expressions
      ☐ syntax => forEach 3 varinats
      ☐ type inferences
      ☐ one argument
      ☐ few arguments => Comparator
      ☐ no argumetns => Runnable
      ☐ lambda with method reference => Runnable

     ☐ Package java.util.function
       ☐ Pure functions
       ☐ Consumer<T> (BiConsumer<T,U>) => forEach
       ☐ Function<T, R> (BiFunction<T,U,R>)
         ☐ compose => plusHalf minus20
         ☐ andThen => vv
         ☐ indentity
       ☐ Predicate<T> (BiPredicate<T, U>) => isEven
         ☐ negate => isOdd
         ☐ and => GT3
         ☐ or => LT1
       ☐ Same for promitives(IntConsumer, DoublePredicate, etc)
       ☐ Comparator default methods
         ☐ comparing => thenComparing => sort by name then by age
       ☐ Supplier => current time
         ☐ Class::new => Object hash
         ☐ Supplier for primitives => random number

    ☐ Streams
      ☐ Imperative VS Declarative
        ☐ What to do vs How to do
      ☐ Common
        ☐ forEach => so
        ☐ filter => only MALEs
        ☐ limit
        ☐ map => names of people
        ☐ peek => show lazy (name, upperCase)
        ☐ reduce => sum of people ages
        ☐ sorted() => by name then by age
        ☐ distinct() => distinct names
        ☐ collect
          ☐ Collectors
            ☐ toList() (Map, Set, etc) => distinct names
            ☐ toMap() => group people to thier hash code
            ☐ groupingBy() => group people by name
              ☐ mapping() => group people by name to their ages
            ☐ joining() => names CSV in upperCase
        ☐ Matching:
          ☐ allMatch => age > 18
          ☐ anyMatch => age == 100
          ☐ noneMatch => age < 0
        ☐ Optional<T> => name starts with "X"
          ☐ get
          ☐ orElse
          ☐ ifPresent
        ☐ Generating streams
          ☐ Collenction.stream()
          ☐ Stream.of() => 1 to 10
          ☐ Stream.generate() => Object.hash
          ☐ Stream.iterate() => from 0 by 5 - 200 times

      ☐ IntStream => Stream of primitives 0 - 20
        ☐ range
        ☐ sum
        ☐ average
        ☐ boxed
        ☐ summaryStatictics => random 1000 numbers get stats
      ☐ Stream on map => entrySet()
      ☐ ParralelStream => forEach print Thread name

    ☐ Utils
      ☐ Files
        ☐ walk => show file tree of D:\Backup
        ☐ lines => show content of text.txt
      ☐ String.chars() show all distinct
    
    ☐ GitHub

