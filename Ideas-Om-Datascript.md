# Om -> Datascript

What if we just jump all the way to a datom store on both the client and the server?  What follows is an exercise on my part in thinking this out loud:

Since every join is really a link (either to one or many), a nested hierarchical query like:
```clojure
[:id :attr1 {:ref2 [:attr2 {:ref3 [:attr3]}]}]
```
can also be described (pseudo-code) in a vector of maps like:
```clojure
[{[:id ?root] [:attr1 {:ref2 ?ref2}]}
 {[:id ?ref2] [:attr2 {:ref3 ?ref3}]}
 {[:id ?ref3] [:attr3]}]
```
If the data in the db looks like:
```clojure
[{:id 1 :attr1 "val1" :ref2 2 :some/other :data}
 {:id 2 :attr2 "val2" :ref3 3 :more :attrs :and "more"}
 {:id 3 :attr3 "val3"}]
```
we'd get back:
```clojure
[{:id 1 :attr1 "attr1" :ref2 2}
 {:id 2 :attr2 "attr2" :ref3 3}
 {:id 3 :attr3 "attr3"}]
```
which is in exactly the same form and order that we requested, and is already normalized.  It's also in almost exactly the same form as in the server DB, just with some pruning of attributes, so the server didn't have to do much.  We can easily reassemble the nested tree, while keeping track of the :ids behind the join keys for delta updates.

## Given:

```clojure
(def c (d/create-conn 
         {:db/ident {:db/unique :db.unique/identity}
          :campaign {:db/valueType :db.type/ref :db/cardinality :db.cardinality/one}
          :campaignList {:db/valueType :db.type/ref :db/cardinality :db.cardinality/one}
          :campaigns {:db/valueType :db.type/ref :db/cardinality :db.cardinality/many}}))

(d/transact! c [{:db/id 21 :dt/type :dt/campaign :campaign/name "campaign 1"}
                {:db/id 22 :dt/type :dt/campaign :campaign/name "campaign 2"}
                {:db/id 23 :dt/type :dt/campaign :campaign/name "campaign 3"}
                
                {:db/id 31 :db/ident :campaign/list :dt/type :dt/list :list/type :dt/campaign}

                {:db/id 1 :name "member 1" :campaign 21}
                {:db/id 2 :name "member 2" :campaigns [21 22 23]}
                {:db/id 3 :name "member 3" :campaignList 31}
                {:db/id 4 :name "member 4" :campaignList [:db/ident :campaign/list]}])
```

## Case 1: using a one to one reference

om query:
```clojure
([:db/id :name {:campaign [:db/id :campaign/name]}] {:db/id 1})
```
db query (unchanged):
```clojure
(d/pull @c [:db/id :name {:campaign [:db/id :campaign/name]}] 1)
```
result:
```clojure
{:db/id 1, :name "member 1", :campaign {:db/id 21, :campaign/name "campaign 1"}}
```

## Case 2: using a one to many reference

om query:
```clojure
([:db/id :name {:campaigns [:db/id :campaign/name]}] {:db/id 2})
```
db query (unchanged):
```clojure
(d/pull @c [:db/id :name {:campaigns [:db/id :campaign/name]}] 2)
```
result:
```clojure
{:db/id 2, :name "member 2", :campaigns [{:db/id 21, :campaign/name "campaign 1"} {:db/id 22, :campaign/name "campaign 2"} {:db/id 23, :campaign/name "campaign 3"}]}
```

## Case 3: using a one to one reference to a list entity that describes a list by `:dt/type`.

om query:
```clojure
([:db/id :name {:campaignList [:db/id :campaign/name]}] {:db/id 3})
```
This one requires special handling due to the layer of abstraction of the list entity.  Since we know that campaignList is a list key, we can remove it from the member query:
```clojure
(d/pull @c [:db/id :name] 3)
```
result:
```clojure
{:db/id 3, :name "member 3"}
```

Then we get the list of campaigns:
```clojure
(d/q '[:find [(pull ?e [:db/id :campaign/name]) ...] :where [?e :dt/type :dt/campaign]] @c)
```
result:
```clojure
[{:db/id 21, :campaign/name "campaign 1"} {:db/id 22, :campaign/name "campaign 2"} {:db/id 23, :campaign/name "campaign 3"}]
```

And finally we merge the list into the member entity:

```clojure 
(merge member3 {:campaignList campaignList})

{:db/id 3, :name "member 3", :campaignList [{:db/id 21, :campaign/name "campaign 1"} {:db/id 22, :campaign/name "campaign 2"} {:db/id 23, :campaign/name "campaign 3"}]}
```



