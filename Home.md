Welcome to the suv-prototype wiki!

**Version 0 - September ‘17**

Before starting the Single User View design I investigated how other similar services had designed their internal views. This seemed like a good starting point as the designs will likely have been iterated and improved from usability testing and research on similar users. This makes my designs less assumption based and more user centric from the start.

Using these screens as inspiration, I threw together very rough initial ideas. Basing these on other internal service designs has an added benefit of enforcing a more consistent internal design pattern across NHSBSA that more services in the future might continue to use. This might make it easier for agents on multiple call streams to pick up other services and go as they will be more familiar with the design.

**Version 1 - November ‘17**

Following from our User Research we found that a number of patients have multiple penalty charges. We also found that agents didn’t like having to click around multiple pages to find these penalty charges.This highlighted the need for multiple records to be prominently displayed on the one page. In response to this I made the assumption that we should need to use tabs. This allowed us to fit everything on one page whilst hopefully maintaining easy access to important information on the record. In addition to this we wanted to discover how agents viewed records. Did they view them based on the customer details or on the penalty charge details? To find an answer to this we A/B tested two different designs that represented each approach.

When we tested these designs it was clear that the customer based view was the view that the users preferred. This view made the most sense to the user and allowed for more tabs to be seen at once. This further reduction of “clicking around” was one of the reasons that the users preferred the view. This also gives agents more context of the overall picture when viewing multpile penalty charges e.g. from the notes on a record.

**Version 2 - January ‘18 **

Version 2 underwent relatively minor amendments with the intention of testing the customer based view on its own. In addition to this we wanted to investigate how agents interact with Penalty Charge records. We added some dummy links so we couldobserve agents behaviour towards those links. Questions that wanted to ask included: Do they look for this functionality? can they find it? What do they expect to happen when they click on these links?

**Version 3 - February ‘18**

This version further explored the functionality of the view. I decided to investigate using draggable modals for this purpose. This is because the user testing revealed that agents expected this pattern and would find it useful to be able to see the record at the same time as they are performing a function.

**Version 4 - March ‘18 (to be usability tested)**

This version has included the lessons learned from v3 as well as additional content and features required to ensure that all functionality of the current service is available in the new one. One of the new features is the patient details input fields. This is a new requirement that opposes the commonly held user understanding that these details should not be changed. They have been designed as input fields to minimise disruption to the user flow by allowing users to quickly make changes. It will be important to user test this feature as it will be new to the majority of agents and we have a limited understanding of how agents would expect this to work. Another thing that will be important to test is whether users expect to see a history of changes and how best to display this. 

Modals that are new or that have changed since v3 will need to be tested with agents to ensure that they can do everything an agent requires them to and in a way that they expect them to.

The inclusion of fields that were missed in the initial prototype versions have also drawn out further usability testing requirement.These fields have proven our limited understanding of some parts of the agents daily processes. One of the main concerns is that we don’t fully understand how HC3’s and Universal Credit impact the figures/dates on the record and how agents process this information. Testing of this may reveal additional user needs, functionalities or modals that are required to improve an agents efficiency. For example, are there any additional calculations we can automatically make for agents? Are there any tools we can provide agents to reduce thinking time, allowing agents to resolve cases quicker?

**Version 5 - post MVP**

We will need to take our findings from the live usage of the service in order to improve and iterate on the design. In addition to this we will need to investigate any additional features or requirements that may be necessary. One of the main considerations will be the role of the back office team and how they will need to interact with the single user view. We may also want to further investigate the manual linking and de linking of records that we had designed for in early versions.Questions around this may include, is it necessary? will it be used by agents? will it actually help agents understand cases or will it just be one more task? What technical constraints might there be?One final consideration that we would be useful to test is around the notes tab. Is there enough space to comfortably read the notes recorded on a case? If it is a problem, how could we increase or better utilise the space?