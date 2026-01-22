# Liebling

This theme is based on Liebling by Eduardo Gómez.
Heavily customized and maintained by Hikmah Aldrin.

how to run this file
go into src/ folder and run this command `npm run zip` 

Liebling is a beautiful and clean Ghost theme that is easy and comfortable to use. **It's free** and you can use it for any kind of content you might have. Now with dark mode 🌓!

If you find this theme useful, please consider to make a donation to support its development! 🙏🏼

<a href="https://ko-fi.com/eddiesigner" target="_blank"><img src="https://res.cloudinary.com/edev/image/upload/v1583011476/button_y8hgt8.png" alt="Donate" style="width: 250px !important; height: 60px !important;" width="250" height="60"></a>

## Ghost 4

This theme has been optimized for Ghost 4, if you are looking for a Ghost 3 compatible version please refer to [this link](https://github.com/eddiesigner/liebling/releases/tag/v.0.9.4).

## Preview

You can see a live demo here: [https://liebling.eduardogomez.io](https://liebling.eduardogomez.io)

![](https://res.cloudinary.com/edev/image/upload/v1583792928/liebling/liebling-promo-desktop.jpg)
<br><br>
![](https://res.cloudinary.com/edev/image/upload/v1570370297/liebling/liebling-promo-mobile.jpg)

## Download

To get the latest version please head over the [releases page](https://github.com/eddiesigner/liebling/releases) and download the file `liebling.zip` of the latest release.

## Documentation

To know how to enable the search, comments, newsletter and more, please head to the [Wiki](https://github.com/eddiesigner/liebling/wiki).

## Features

### General features

* Clean and beautiful design 💅🏼
* Lightning fast ⚡️
* Fully responsive, looks great on any device 📱
* Compatible with modern browsers 💻
* Fast support 📞

### Ghost features

* Subscription form [more info here](https://github.com/eddiesigner/liebling/wiki/How-to-enable-subscribers)
* Multiple authors
* Logo support
* Secondary menu
* Featured posts and pages
* Post, Page, Tag, Authors, pages
* Koenig editor
* Bookmark card
* Gallery card
* Blog title and description
* Cover image for Home, Post, Page, Tag, Author pages
* Author avatar, bio, location, website and social links
* Facebook and Twitter social links
* Reading time
* Next and Previous post navigation
* Primary tag in posts

### Liebling unique features

* Dark mode
* Search
* Custom Subscribe page
* Custom authors page
* Custom error page
* Medium style image zoom
* Comments with Disqus
* Share post on Facebook and Twitter
* Slider for featured posts
* Support for normal, wide and full images in posts
* Reading progress indicator
* RTL language support

## Localization

* English
* Spanish
* German by [D3473R](https://github.com/D3473R)
* Informal german by [D3473R](https://github.com/D3473R)
* Bulgarian by [clappingmonkey](https://github.com/clappingmonkey)
* Vietnamese by [hiensarahly](https://github.com/hiensarahly)
* Italian by [vignini](https://github.com/vignini)
* French by [v1nc3nt-fr](https://github.com/v1nc3nt-fr)
* Informal french by [v1nc3nt-fr](https://github.com/v1nc3nt-fr)
* Portuguese by [ivomota](https://github.com/ivomota)
* Arabic by [allamiro](https://github.com/allamiro)
* Polish by [otlet](https://github.com/otlet)
* Brazilian portuguese by [pedrinholula](https://github.com/pedrinholula)
* Russian by [stereohorse](https://github.com/stereohorse)
* Kyrgyz by [januchaos](https://github.com/januchaos)
* Hebrew by [cohen604](https://github.com/cohen604)
* Turkish by [mskoroglu](https://github.com/mskoroglu)
* Romanian by [dsecareanu](https://github.com/dsecareanu)
* Chinese Simplified by [IvyB](https://github.com/IvyB)
* Indonesian by [iqbalbinsb](https://github.com/iqbalbinsb), [khannedy](https://github.com/khannedy)
* Lithuanian by [pintom](https://github.com/pintom)
* Dutch by [Qballjos](https://github.com/Qballjos)
* Traditional Chinese by [weixiang](https://github.com/weixiang)
* Persian (Farsi) by [Aminoiz](https://github.com/Aminoiz)
* Ukrainian by [partizan007](https://github.com/partizan007)
* Kazakh by [arshyn-t](https://github.com/arshyn-t)
* Korean by [chocosobo](https://github.com/chocosobo)
* Japanese by [ViaSnake](https://github.com/ViaSnake)
* Czech by [Fjuro](https://github.com/Fjuro)

## Tests performed

* W3C Markup Validation: [Correct validation](https://validator.w3.org/nu/?doc=https%3A%2F%2Fliebling.eduardogomez.io%2F)
* Ghost GScan: [100/100 points](https://gscan.ghost.org/)
* GTmetrix PageSpeed Score: **A (97%)**
* PageSpeed Insights: **94/100** (mobile) **99/100** (desktop)
* Pingdom Performance Grade: **A 91**

## Theme development

Thanks to [D3473R](https://github.com/D3473R) 💪🏼 for creating a development environment with Docker. From now on you can work on this theme without installing a Ghost instance on your local machine. With two commands you have an instant development setup and you can build the theme for production.

Please take a look to this page to see how it works: https://github.com/eddiesigner/liebling/wiki/Theme-development-with-Docker

## Help and Support

If you have any questions or troubles with this product, please feel free to open an issue [here](https://github.com/eddiesigner/liebling/issues).

## Contributing

Contributions are very welcome. First, please read the [Pull Request Guidelines](https://github.com/eddiesigner/liebling/wiki/Pull-Request-Guidelines) on the wiki.

## Related

* [Firma](https://gum.co/ZXLha) - Ghost theme that can be used by startups to large companies to publish any kind of articles related to their business. It stands out for its clean design and is able to adapt to any company's identity.

* [Weiss Pro](https://gum.co/pzvDn) - Modern and beautiful Ghost theme ready to make your content shine.

## License

Copyright (c) 2019-2020 Eduardo Gómez. Released under the [MIT license](https://github.com/eddiesigner/liebling/blob/master/LICENSE).

## Credits

All the photos I used in this theme were taken from [Unsplash](https://unsplash.com)


```js
├── .env.example
├── .eslintrc.js
├── .gitignore
├── .prettierrc.json
├── .vscode
│   ├── extensions.json
├── README.md
├── index.html
├── package-lock.json
├── package.json
├── postcss.config.js
├── public
├── src
│   ├── App.vue
│   ├── assets
│   ├── components
│   │   ├── basics
│   │   │   ├── BaseCheckbox.vue
│   │   │   ├── BaseInputPassword.vue
│   │   │   ├── BaseInputText.vue
│   │   │   ├── BaseRadio.vue
│   │   │   ├── BaseRadioGroup.vue
│   │   │   ├── BaseSwitch.vue
│   │   │   ├── BaseTime.vue
│   │   │   ├── ComponentForm.vue
│   │   ├── commons
│   │   │   ├── CardPlanning.vue
│   │   │   ├── ModalLogout.vue
│   │   │   ├── ModalRemove.vue
│   │   │   ├── PartSidebarList.vue
│   │   │   ├── StepperNewer.vue
│   │   │   ├── ViewPage404.vue
│   │   │   ├── ViewPageEmailVerify.vue
│   │   ├── feat-auth
│   │   │   ├── ViewPasswordChange.vue
│   │   │   ├── ViewPasswordForgot.vue
│   │   │   ├── ViewSignIn.vue
│   │   │   ├── ViewSignUp.vue
│   │   ├── feat-board
│   │   │   ├── PartCardSummary.vue
│   │   │   ├── PartCardSummaryDark.vue
│   │   │   ├── PartMenu.vue
│   │   │   ├── SectionChart.vue
│   │   │   ├── SectionHeader.vue
│   │   │   ├── SectionReportWeekly.vue
│   │   │   ├── ViewDashboard.vue
│   │   ├── feat-broadcast
│   │   │   ├── ModalNewTemplate.vue
│   │   │   ├── ModalPublishBroadcast.vue
│   │   │   ├── ModalPublishTemplate.vue
│   │   │   ├── SectionContentBroadcast.vue
│   │   │   ├── SectionContentTemplate.vue
│   │   │   ├── SectionNewerFirst.vue
│   │   │   ├── SectionNewerSecond.vue
│   │   │   ├── SectionNewerThird.vue
│   │   │   ├── SectionPanelBroadcast.vue
│   │   │   ├── SectionPanelTemplate.vue
│   │   │   ├── ViewBroadcast.vue
│   │   │   ├── ViewBroadcastNewer.vue
│   │   │   ├── ViewBroadcastResult.vue
│   │   │   ├── ViewBroadcastTemplate.vue
│   │   ├── feat-chat
│   │   │   ├── PartChatProfile.vue
│   │   │   ├── PartMenuStatus.vue
│   │   │   ├── ViewChat.vue
│   │   │   ├── chat-bubble
│   │   │   │   ├── BChatAudio.vue
│   │   │   │   ├── BChatButton.vue
│   │   │   │   ├── BChatDocx.vue
│   │   │   │   ├── BChatImg.vue
│   │   │   │   ├── BChatListBtn.vue
│   │   │   │   ├── BChatLocation.vue
│   │   │   │   ├── BChatText.vue
│   │   │   │   ├── BChatVideo.vue
│   │   │   │   ├── PartMessage.vue
│   │   │   │   ├── generics
│   │   │   │   │   ├── UButton.vue
│   │   │   │   │   ├── UFooter.vue
│   │   │   │   │   ├── UHeader.vue
│   │   │   │   │   ├── UText.vue
│   │   │   ├── chat-list
│   │   │   │   ├── PartChatFilter.vue
│   │   │   │   ├── PartContact.vue
│   │   │   │   ├── SectionChatContact.vue
│   │   │   ├── chat-room
│   │   │   │   ├── PartContentEmpty.vue
│   │   │   │   ├── PartContentMessage.vue
│   │   │   │   ├── SectionChatContent.vue
│   │   ├── feat-contact
│   │   │   ├── ModalNewContact.vue
│   │   │   ├── ModalNewContactGroup.vue
│   │   │   ├── PartFilterContact.vue
│   │   │   ├── SectionContentContact.vue
│   │   │   ├── SectionContentContactGroup.vue
│   │   │   ├── SectionPanelContact.vue
│   │   │   ├── SectionPanelContactGroup.vue
│   │   │   ├── ViewContact.vue
│   │   │   ├── ViewContactGroup.vue
│   │   ├── feat-integration
│   │   │   ├── ModalChatGreeting.vue
│   │   │   ├── ModalChatResponder.vue
│   │   │   ├── ModalNewChatbot.vue
│   │   │   ├── PartDetailWhatsappCloud.vue
│   │   │   ├── SectionContentAppServices.vue
│   │   │   ├── SectionContentChatGreeting.vue
│   │   │   ├── SectionContentChatResponder.vue
│   │   │   ├── SectionContentChatbot.vue
│   │   │   ├── SectionContentSocialFacebook.vue
│   │   │   ├── SectionContentSocialInstagram.vue
│   │   │   ├── SectionContentSocialTelegram.vue
│   │   │   ├── SectionContentSocialTiktok.vue
│   │   │   ├── SectionContentSocialWhatsapp.vue
│   │   │   ├── SectionContentSocialWhatsappCloud.vue
│   │   │   ├── SectionPanelIntegration.vue
│   │   │   ├── ViewIntegration.vue
│   │   ├── feat-report
│   │   │   ├── SectionChart.vue
│   │   │   ├── SectionContentReportAgent.vue
│   │   │   ├── SectionContentReportCustomer.vue
│   │   │   ├── SectionContentReportUsage.vue
│   │   │   ├── SectionPanelReport.vue
│   │   │   ├── ViewReport.vue
│   │   ├── feat-setting
│   │   │   ├── ModalNewAgent.vue
│   │   │   ├── ModalNewDivision.vue
│   │   │   ├── PartFilterAgent.vue
│   │   │   ├── SectionContentAccount.vue
│   │   │   ├── SectionContentAgentDivision.vue
│   │   │   ├── SectionContentAgentManagement.vue
│   │   │   ├── SectionContentNotification.vue
│   │   │   ├── SectionContentSatisfaction.vue
│   │   │   ├── SectionPanelSetting.vue
│   │   │   ├── ViewSetting.vue
│   │   ├── feat-user
│   │   │   ├── ViewUserEdit.vue
│   │   ├── feat-user-plan
│   │   │   ├── PartHeader.vue
│   │   │   ├── PartLanguage.vue
│   │   │   ├── SectionStep01.vue
│   │   │   ├── SectionStep02.vue
│   │   │   ├── SectionStep03.vue
│   │   │   ├── SectionStep04.vue
│   │   │   ├── SectionStep05.vue
│   │   │   ├── SectionStepFinished.vue
│   │   │   ├── ViewStart.vue
│   │   ├── samples
│   │   │   ├── SectionDesignButton.vue
│   │   │   ├── SectionDesignCheckbox.vue
│   │   │   ├── SectionDesignColor.vue
│   │   │   ├── SectionDesignRadio.vue
│   │   │   ├── SectionDesignSwitch.vue
│   │   │   ├── SectionDesignTypography.vue
│   │   │   ├── ViewDesign.vue
│   │   ├── templates
│   │   │   ├── LayoutAdmin.vue
│   │   │   ├── LayoutAuth.vue
│   │   │   ├── LayoutBlank.vue
│   ├── composables
│   │   ├── commons.ts
│   │   ├── component.basics.ts
│   │   ├── page.auth.password-change.ts
│   │   ├── page.auth.password-forgot.ts
│   │   ├── page.auth.signin.ts
│   │   ├── page.auth.signup.ts
│   │   ├── page.broadcast.panel-broadcast.ts
│   │   ├── page.broadcast.panel-template.ts
│   │   ├── page.broadcast.publish-template.ts
│   │   ├── page.broadcast.section-content-template.ts
│   │   ├── page.chat.ts
│   ├── dependencies
│   │   ├── constants
│   │   │   ├── component-maps.ts
│   │   │   ├── locale-maps.ts
│   │   │   ├── request-maps.ts
│   │   │   ├── router-maps.ts
│   │   ├── helpers
│   │   │   ├── http-client.ts
│   │   │   ├── util-of-object.ts
│   │   │   ├── util-of-string.ts
│   │   │   ├── util-of-timer.ts
│   │   ├── methods
│   │   │   ├── _method.ts
│   │   │   ├── auth-method.ts
│   │   │   ├── contact-method.ts
│   │   │   ├── socket.ts
│   │   │   ├── user-method.ts
│   │   ├── provider
│   │   │   ├── ChatKey.ts
│   │   ├── types
│   │   │   ├── agent-division.ts
│   │   │   ├── agent.ts
│   │   │   ├── billing.ts
│   │   │   ├── chat.ts
│   │   │   ├── contact.ts
│   │   │   ├── helpers.ts
│   │   │   ├── message.ts
│   │   │   ├── pagination.ts
│   │   │   ├── response.ts
│   │   │   ├── setting.ts
│   │   │   ├── template.ts
│   │   │   ├── ticket.ts
│   │   │   ├── user.ts
│   ├── global-vue.d.ts
│   ├── global.d.ts
│   ├── locales
│   │   ├── en
│   │   │   ├── en.commons.json
│   │   │   ├── en.feat-auth.json
│   │   │   ├── en.feat-broadcast.json
│   │   │   ├── en.feat-chat.json
│   │   │   ├── en.feat-user.json
│   │   ├── id
│   │   │   ├── id.commons.json
│   │   │   ├── id.feat-auth.json
│   │   │   ├── id.feat-broadcast.json
│   │   │   ├── id.feat-chat.json
│   │   │   ├── id.feat-user.json
│   ├── main.ts
│   ├── pages
│   │   ├── page-auth-change.vue
│   │   ├── page-auth-forgot.vue
│   │   ├── page-auth-login.vue
│   │   ├── page-auth-register.vue
│   │   ├── page-broadcast-new.vue
│   │   ├── page-broadcast-result.vue
│   │   ├── page-broadcast-template.vue
│   │   ├── page-broadcast.vue
│   │   ├── page-chat.vue
│   │   ├── page-contact-group.vue
│   │   ├── page-contact.vue
│   │   ├── page-email-verify.vue
│   │   ├── page-home.vue
│   │   ├── page-integration.vue
│   │   ├── page-report.vue
│   │   ├── page-setting.vue
│   │   ├── page-user-edit.vue
│   │   ├── page-user-plan.vue
│   │   ├── page-ux-design.vue
│   ├── router.ts
│   ├── stores
│   │   ├── auth.ts
│   │   ├── chat.ts
│   │   ├── profile-user.ts
│   │   ├── setting.ts
│   ├── vite-env.d.ts
├── tailwind.config.js
├── tsconfig.json
├── tsconfig.node.json
├
```
